# Sistem Rekap & Klasifikasi Laporan Kegiatan Organisasi / UKM (Sprint 1)

Purwarupa *core logic* (`core.py`) untuk mengekstrak laporan naratif kegiatan organisasi/UKM menjadi format JSON terstruktur (*Human-in-the-Loop*: pengurus inti meninjau hasil ekstraksi sebelum rekap kegiatan).

## Skema Keluaran JSON
- `nama_kegiatan_atau_divisi`: Nama kegiatan atau divisi pelapor (atau `"Tidak Diketahui"`)
- `ringkasan_progres`: Ringkasan progres kegiatan (atau `"Tidak Diketahui"`)
- `status_kendala`: `"Ada"`, `"Tidak Ada"`, atau `"Tidak Diketahui"`
- `kebutuhan_tindak_lanjut`: Tindakan/dukungan pengurus inti yang dibutuhkan (atau `"Tidak Diketahui"`)

## Panduan Instalasi & Menjalankan Purwarupa
1. **Clone repositori**
   ```bash
   git clone [https://github.com/khosyalbuchary/tugas-ai-sprint1.git](https://github.com/khosyalbuchary/tugas-ai-sprint1.git)
   cd tugas-ai-sprint1