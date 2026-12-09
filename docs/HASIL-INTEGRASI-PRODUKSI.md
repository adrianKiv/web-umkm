# Hasil Integrasi Produksi — Laravel ⇄ Service Go

Tanggal verifikasi: 21 November 2026
Objek: App Service `umkmupi` (www.kulinerupi.app) → Container App `rekomendasi-go`

## 1. Yang terbukti bekerja

| Uji | Hasil | Bukti |
|---|---|---|
| Merge ke `main` ter-deploy | OK | landing 200, 22–27 kartu UMKM |
| Artefak Go tidak terekspos | OK | `/go-umkm/parity/cbf_reference.php`, `/go-umkm/Dockerfile`, `/docs/*` → **404** |
| Service Go hidup | OK | `GET /healthz` → 200 `{"status":"ok"}` 0,11–0,32 s |
| Auth API key | OK | POST tanpa key → 401 |
| Paritas produksi (php vs go) | OK | 10 `id_umkm` identik pada data produksi (144 umkm) |
| Laravel benar-benar memanggil Go | OK (sebagian) | log App Service: `cbf-paritas: sama {"top":[],"lama_ms_go":15.966}`; Log Analytics ACA: `POST /api/v1/rekomendasi durasi=16.09ms` |

Jadi jalur integrasi **tidak** gagal karena config cache. `config:cache` di `startup.sh`
membaca app settings dengan benar; `REKOMENDASI_ENGINE=go` memang aktif.

## 2. Temuan: TLS handshake App Service → ACA tidak stabil

Gejala (log Laravel produksi, `LOG_CHANNEL=stderr`):

```
production.DEBUG:   cbf-paritas: sama {"top":[],"lama_ms_go":15.966}
production.WARNING: cbf-service gagal, fallback ke PHP {"sebab":"koneksi",
  "detail":"cURL error 28: SSL connection timeout"}
```

Rasio pengamatan: ±1 sukses berbanding 3–4 gagal, **setelah** service dipaksa hangat
(`min-replicas 1`) dan timeout dinaikkan 0,8 s → 3,0 s. Service yang sama, dipanggil
dari laptop, konsisten 200 dalam 0,11–0,32 s.

Kesimpulan: bukan cold start, bukan API key, bukan timeout terlalu pendek.
Yang gagal adalah *handshake TLS* dari egress App Service ke ingress publik
Container Apps (environment `cae-umkmupi`, tipe Express, region Indonesia Central).

Kandidat penyebab (belum diisolasi):
1. Ingress environment Express membatasi/menjatuhkan koneksi baru dari egress App Service.
2. Resolusi/DNS egress App Service ke `*.azurecontainerapps.io` kadang lambat.
3. Perbedaan stack TLS (PHP cURL/OpenSSL 3 vs ingress ACA).

## 3. Dampak dan mitigasi

- Fallback ke PHP berjalan sesuai desain: halaman tetap benar walau service gagal.
- Biaya fallback: setiap request menunggu sampai timeout. Karena itu, setelah
  pengujian, produksi dikembalikan ke:

```
REKOMENDASI_ENGINE = php     (nol overhead, perilaku = sebelum ada Go)
REKOMENDASI_TIMEOUT = 0.8
LOG_CHANNEL         = stack  (kembali ke log file seperti semula)
min-replicas ACA    = 0      (hemat kuota: ±625 vCPU-detik/bulan untuk 5.000 request)
```

## 4. Rekomendasi lanjutan (kalau integrasi ingin dipakai produksi)

1. **VNet integration + internal ingress** — App Service diintegrasikan ke VNet,
   Container Apps environment `internal`, panggil lewat nama internal. Menghapus
   jalur internet sepenuhnya; ini yang paling benar secara arsitektur.
2. **Naikkan timeout ke 2–3 s + retry 1×** — menutupi handshake yang lambat,
   dengan konsekuensi sebagian request lambat.
3. **Ganti jalur**: taruh logika Go di belakang API Management / Front Door yang
   menstabilkan koneksi, atau bungkus CBF sebagai binary CLI di dalam App Service
   (tidak bisa: code deploy satu proses).

Untuk sidang: mode `php` tetap default. Demo integrasi cukup dengan
`REKOMENDASI_ENGINE=shadow` beberapa menit **setelah** `curl /healthz` untuk
memanaskan replika, lalu kembalikan ke `php`.

## 5. Bahan untuk skripsi

- Paritas algoritma: 21/21 skenario identik di lokal; 10/10 `id_umkm` identik di data produksi.
- Perbaikan performa murni di sisi algoritma: muat data + skor ±52 ms (PHP) vs ±1,5 ms (Go).
- Namun halaman hanya naik ±11% karena ±110 ms sisanya eager loading 4.224 rating + render Blade.
- Temuan operasional: memindahkan CBF ke service terpisah menambah **satu titik gagal
  jaringan baru**; desain fallback adalah bagian dari kontribusi, bukan tambahan opsional.
