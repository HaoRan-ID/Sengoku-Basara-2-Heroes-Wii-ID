# Sengoku Basara 2 Heroes (Wii) — Mod Translasi Bahasa Indonesia (Complete 100% Latin Edition) [v1.0]

> **PENTING — Pahami Jenis File di Halaman Ini:**
> Repositori GitHub ini **hanya menyediakan file patch (`.xdelta`)** dan **tidak menyertakan file game (`.iso` / `.rvz`)**.
> - **Sudah punya file `Basara_Heroes_2.iso` (Jepang asli)?** Unduh file `Basara_Heroes_2_INDO_Complete100_v1.0.xdelta` di menu **[Releases](../../releases)** sebelah kanan, lalu tambal menggunakan **Delta Patcher** (PC) atau **UniPatcher** (Android).

---

## Cakupan Lokalisasi (Complete 100% Latin Edition)
- **100% Dialog Cerita & Pertempuran:** Seluruh rute *Story Mode*, *Conquest (Tenka Touitsu)*, *Free Battle*, *Grand Tournament*, dan *2P Mode* (5.297 arsip dialog) diterjemahkan ke Bahasa Indonesia.
- **100% Menu Teks & Ensiklopedia:** Seluruh deskripsi 240 senjata, zirah, item, jurus khusus, info musuh, hingga biografi 30 karakter di *Gallery*.
- **Konversi Grafis UI & Nama ke Alfabet Latin:** Tombol menu, layar persiapan, banner notifikasi misi, nama karakter playable, jenderal musuh, nama pasukan, hingga judul stage telah dikonversi ke alfabet Latin / Bahasa Indonesia.
- **Game ID Tetap `RBSJ08`:** Save data lama dan profil kontrol layar sentuh bawaan otomatis terbaca.

---

## Syarat File Sumber (Source ISO)
Patch **wajib** diterapkan pada file **`.iso` standar** (bukan `.rvz` atau `.wbfs`):
- **Game:** Sengoku Basara 2 Heroes (Japan)
- **Game ID:** `RBSJ08`
- **Ukuran ISO Asli:** `4.699.979.776 bytes`
- **SHA-256 ISO Asli:** `21A124486F885C848831A2546AC3056BFBCDE404C7DBD6A249CED74A2FAE5147`

*(Jika file game Anda masih berformat `.rvz` atau `.wbfs`, konversi dulu menjadi `.iso` melalui Dolphin Emulator: Klik kanan game → **Convert File...** → pilih format **ISO**).*

---

## Cara Pemasangan (Patching)

### A. Pengguna PC (Windows / Linux — Dolphin Emulator)
1. Unduh file **`Basara_Heroes_2_INDO_Complete100_v1.0.xdelta`** dari halaman **[Releases](../../releases)**.
2. Unduh aplikasi **Delta Patcher** (`DeltaPatcher.exe`).
3. Buka Delta Patcher:
   - **Original file:** Pilih file `Basara_Heroes_2.iso` (Jepang asli).
   - **XDelta patch:** Pilih file `.xdelta` yang baru diunduh.
4. Klik **Apply patch** dan tunggu sekitar 50 detik hingga selesai.
5. *(Opsional)* Konversi kembali ISO hasil patch ke `.rvz` lewat Dolphin (*Klik kanan → Convert File → RVZ*) untuk menghemat ruang penyimpanan.

### B. Pengguna Android (Dolphin / B2HWii-Android `PotatoRecomp`)
1. Pastikan file game Anda sudah berformat `.iso` (bukan `.rvz`).
2. Unduh aplikasi **UniPatcher** (Android) dan file `.xdelta` dari halaman **[Releases](../../releases)**.
3. Buka **UniPatcher**:
   - **Patch file:** Pilih file `.xdelta`.
   - **ROM file:** Pilih file `Basara_Heroes_2.iso`.
   - **Output file:** Tentukan nama file output (misalnya `Basara_Heroes_2_INDO_COMPLETE_100.iso`), lalu tekan tombol simpan/apply.
4. Buka **B2HWii-Android** atau **Dolphin Emulator**, lalu muat file ISO hasil patch tersebut.

---

## Tips Khusus Pengguna B2HWii-Android (`PotatoRecomp`)
1. **Pop-up *"Ini bukan disc asli"*:** Saat pertama kali memilih file game hasil modifikasi, aplikasi akan menampilkan peringatan bahwa ukuran `linkData.afs` berbeda dari disc ori. Langsung tekan tombol **TETAP MAIN**—game akan berjalan normal.
2. **Memuat Save Data Lama (`basara2w.dat`):** Karena Game ID tetap **`RBSJ08`**, save data lama tetap kompatibel. Jika save data lama gagal dimuat atau tertimpa save baru yang kosong:
   - Buka **Pengaturan HP → Aplikasi → B2HWii-Android → Penyimpanan → Hapus Data & Cache (*Clear Data & Cache*)**.
   - Buka ulang aplikasi, pilih file `.rvz`/`.iso` Bahasa Indonesia, tekan **TETAP MAIN**, lalu impor ulang file save lama Anda.

---

## Catatan Rilis (Known Issues v1.0)
- Game 100% *playable* dan stabil di Dolphin Emulator maupun B2HWii-Android.
- Masih terdapat beberapa detail minor pada pemotongan teks panjang dan tampilan elemen UI tertentu yang akan dirapikan bertahap pada pembaruan berikutnya.
- Jika menemukan *typo* atau bug tampilan baru, silakan laporkan melalui tab **[Issues](../../issues)** atau kolom komentar komunitas beserta tangkapan layarnya.

## Kredit
- **Lokalisasi & Rekayasa Biner:** HaoRan-ID
