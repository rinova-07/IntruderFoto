# Foto Penyusup (IntruderFoto)

Aplikasi Android yang memotret otomatis orang yang salah memasukkan PIN / pola / sandi HP kamu, lewat kamera depan. Fotonya tersimpan di galeri (Pictures / IntruderFoto) dan bisa dikirim otomatis ke Google Drive atau Telegram.

> **Catatan:** aplikasi ini tidak bisa memotret face unlock — hanya PIN, pola, dan sandi yang gagal.

## Cara Pakai (3 langkah)

1. **Aktifkan Admin Perangkat** — ketuk tombol 1 di Beranda.
2. **Izinkan Kamera** — ketuk tombol 2 di Beranda.
3. **Aktifkan Perlindungan** — ketuk tombol 3 di Beranda.

Selesai. Kalau ada yang salah memasukkan PIN / pola / sandi, kamera depan langsung memotret.

## Cara Pasang Bot Telegram (kirim foto otomatis)

Supaya foto penyusup terkirim otomatis ke Telegram kamu, buat dulu bot Telegram sendiri. Gratis, 5 menit.

### 1. Buat bot di @BotFather

1. Buka Telegram, cari **@BotFather**, buka chat-nya.
2. Kirim `/newbot`.
3. BotFather minta **nama bot** — isi bebas, contoh: `Foto Penyusup`.
4. BotFather minta **username bot** — harus diakhiri `bot`, contoh: `fotopnyusup_bot`. Harus unik, kalau sudah dipakai orang lain, coba nama lain.
5. BotFather membalas dengan **token bot**, bentuknya seperti ini:
   ```
   1234567890:AAEhBOweik6ad9r_QXMENQjcrGbqCr1Qz4
   ```
   **Salin token ini** (jangan dibagikan ke orang lain).

### 2. Kirim /start ke bot kamu

1. Buka bot yang baru dibuat (cari username-nya di Telegram, contoh `@fotopnyusup_bot`).
2. Ketuk **START** (atau kirim `/start`).
3. Langkah ini wajib — bot tidak bisa mengirim pesan ke kamu kalau kamu belum pernah chat dengannya.

### 3. Dapatkan Chat ID kamu

Chat ID adalah nomor identitas chat kamu dengan bot. Ada dua cara:

**Cara A — otomatis dari aplikasi (paling mudah):**
1. Di aplikasi Foto Penyusup, buka **Beranda → Kirim otomatis → Telegram**.
2. Tempel **token bot** di kolom Token.
3. Tekan tombol **"Tes Bot & Isi Chat ID Otomatis"**.
4. Aplikasi mengambil Chat ID dari pesan `/start` terakhir kamu dan mengisinya sendiri.

**Cara B — manual lewat browser:**
1. Buka di browser (Chrome di HP juga bisa):
   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```
   Ganti `<TOKEN>` dengan token bot kamu (tanpa tanda `< >`).
2. Cari bagian `"chat":{"id":123456789}` — angka itulah Chat ID kamu.
3. Masukkan angka itu ke kolom **Chat ID Telegram** di aplikasi.

### 4. Aktifkan di aplikasi

1. Di aplikasi, centang **"Telegram (otomatis, pakai bot)"**.
2. Pastikan token dan Chat ID sudah terisi.
3. Tekan **"Tes Bot & Isi Chat ID Otomatis"** — kalau berhasil, kamu menerima pesan tes dari bot.
4. Tekan **"Tes Kirim"** untuk mengirim ulang foto terakhir sebagai percobaan.

Selesai. Setiap ada yang salah memasukkan PIN / pola / sandi, fotonya langsung terkirim ke Telegram kamu.

## Kirim ke Google Drive

1. Di **Beranda → Kirim otomatis**, centang **"Google Drive (simpan ke folder Drive)"**.
2. Ketuk **"Pilih Folder Drive"**, pilih folder tujuan di Drive.
3. Foto yang tertangkap otomatis tersimpan ke folder itu.

## Lupa PIN aplikasi?

Nonaktifkan Admin Perangkat (Pengaturan HP → Keamanan → Admin perangkat), lalu uninstall dan install ulang aplikasi.

## Keamanan

Aplikasi ini memakai **AntiMod**: aplikasi yang ditandatangani dengan kunci berbeda dari aslinya akan menolak berjalan ("Aplikasi sudah diubah").

---
**RINOVA**
---
