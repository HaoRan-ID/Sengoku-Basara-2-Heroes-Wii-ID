# Sengoku Basara 2 Heroes (Wii) — Mod Translasi Bahasa Indonesia [v0.9 Public Beta]

Proyek lokalisasi **100% Bahasa Indonesia** untuk game **Sengoku Basara 2 Heroes (Nintendo Wii — Game ID: `RBSJ08`)**. Dapat dimainkan di **Dolphin Emulator (PC/Android)**, konsol Wii, maupun aplikasi portingan Android seperti **B2HWii-Android (`PotatoRecomp`)**.

> **PENTING — Pahami Jenis File di Halaman Ini:**
> Repositori GitHub ini **hanya menyediakan file patch (`.xdelta`, ~400 MB)** dan **tidak menyertakan file game (`.iso`/`.rvz`)**.

## Fitur Utama
- **100% Dialog Cerita & Pertempuran:** Seluruh rute *Story Mode*, *Conquest (Tenka Touitsu)*, *Free Battle*, *Grand Tournament*, dan *2P Mode* (5.297 arsip dialog).
- **100% Menu Teks & Ensiklopedia:** Seluruh deskripsi 240 senjata, zirah, item, jurus khusus, info musuh, hingga biografi 30 karakter di *Gallery*.
- **Lokalisasi Grafis UI (Varian Full UI):** Tombol layar judul, pilihan mode, layar persiapan, hingga banner notifikasi misi dalam Bahasa Indonesia.
- **Game ID Tetap `RBSJ08`:** Save data lama dan profil kontrol layar sentuh bawaan otomatis terbaca.

## Varian Patch yang Tersedia (Unduh di Menu *Releases*)
1. **`Basara_Heroes_2_INDO_FullUI_v0.9.xdelta`** — Terjemahan teks 100% + tombol & banner grafis menu Bahasa Indonesia.
2. **`Basara_Heroes_2_INDO_CleanText_v0.9.xdelta`** — Terjemahan teks 100% dengan tampilan tombol/logo grafis Jepang original.

## Syarat File Sumber (Source ISO)
Patch **wajib** diterapkan pada file **`.iso` standar** (bukan `.rvz` atau `.wbfs`):
- **Game:** Sengoku Basara 2 Heroes (Japan)
- **Game ID:** `RBSJ08`
- **Ukuran ISO Asli:** `4.699.979.776 bytes`
- **SHA-256 ISO Asli:** `21A124486F885C848831A2546AC3056BFBCDE404C7DBD6A249CED74A2FAE5147`

*(Jika file game Anda masih berformat `.rvz` atau `.wbfs`, konversi dulu menjadi `.iso` melalui Dolphin Emulator: Klik kanan game → **Convert File...** → pilih format **ISO**).*

---

## Cara Pemasangan (Patching)

### A. Untuk Pengguna PC (Windows / Linux)
1. Unduh file `.xdelta` pilihan Anda dari halaman **[Releases](../../releases)**.
2. Unduh aplikasi **Delta Patcher** (`DeltaPatcher.exe`).
3. Buka Delta Patcher:
   - **Original file:** Pilih file `Basara_Heroes_2.iso` (Jepang asli).
   - **XDelta patch:** Pilih file `.xdelta` yang baru diunduh.
4. Klik **Apply patch** dan tunggu hingga proses selesai.
5. *(Opsional)* Untuk menghemat penyimpanan (dari 4,37 GB menjadi ~3,4 GB), konversi kembali ISO hasil patch ke `.rvz` lewat Dolphin (*Klik kanan → Convert File → RVZ*).

### B. Untuk Pengguna Android (Dolphin / B2HWii-Android)
1. Pastikan file game Anda sudah berformat `.iso` (bukan `.rvz`).
2. Unduh aplikasi **UniPatcher** (Android) dan file `.xdelta` dari halaman **[Releases](../../releases)**.
3. Buka **UniPatcher**:
   - **Patch file:** Pilih file `.xdelta`.
   - **ROM file:** Pilih file `Basara_Heroes_2.iso`.
   - **Output file:** Tentukan nama output (misalnya `Basara_Heroes_2_INDO.iso`), lalu tekan tombol simpan/apply.
4. **Menjalankan di B2HWii-Android (`PotatoRecomp`) / Dolphin:**
   - Buka **B2HWii-Android** atau **Dolphin Emulator**, arahkan direktori game ke file ISO hasil patch tersebut.
   - Karena ID disc tetap `RBSJ08`, tombol virtual bawaan B2HWii-Android dan save data lama akan langsung aktif otomatis.

---

## Catatan Versi Beta (Known Issues v0.9)
- Pada varian **Full UI**, beberapa label tombol menu utama dan sub-menu masih sedikit terpotong di sisi kanan serta memerlukan penyesuaian jarak huruf (*kerning*).
- Beberapa ilustrasi panduan strategi (*tutorial*) dan kaligrafi judul *stage* masih menggunakan aset asli Jepang.
- Seluruh alur permainan dan *save data* berjalan stabil tanpa *crash*. Perbaikan tata letak UI akan hadir di pembaruan **v1.0**.

##### Tips Penting untuk Pengguna B2HWii-Android (Agar Save Lama Terbaca & Tidak Stuck):
​1. Jika muncul pop-up "Ini bukan disc asli", cukup tekan TETAP MAIN (notifikasi ini muncul karena ukuran arsip terkompresi mod lebih ringkas dari disc ori, tetapi struktur data tetap 100% utuh).
  
​2. Jika gagal memuat save data lama (basara2w.dat) atau tertimpa save kosong: Lakukan Hapus Data & Cache (Clear Data & Cache) pada aplikasi B2HWii-Android lewat Pengaturan HP terlebih dahulu, lalu buka ulang aplikasinya, pilih file .rvz/.iso Bahasa Indonesia, tekan TETAP MAIN, dan baru impor kembali file save lama Anda.

## Kredit
- **Lokalisasi & Rekayasa Biner:** HaoRan-ID
