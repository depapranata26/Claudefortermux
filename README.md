# Claude Code untuk Termux Android

Wrapper untuk menjalankan binary resmi [Claude Code](https://github.com/anthropics/claude-code) pada Termux Android `aarch64`/`arm64`.

Binary Claude Code Linux membutuhkan glibc, sedangkan Android menggunakan bionic. Installer ini memasang `glibc-runner`, mengunduh binary resmi untuk `linux-arm64`, memverifikasi checksum, lalu menyesuaikan interpreter ELF agar dapat dijalankan dari Termux.

> Proyek komunitas ini tidak berafiliasi dengan atau didukung oleh Anthropic. Anda tetap memerlukan akun Claude yang memenuhi syarat untuk memakai Claude Code.

**Pengembang:** Depa Pranata

## Persyaratan

- Perangkat Android 64-bit ARM (`aarch64`)
- Aplikasi Termux yang terbaru, sebaiknya dari [F-Droid](https://f-droid.org/packages/com.termux/) atau GitHub Termux
- Koneksi internet dan sekitar 350 MB ruang kosong untuk binary serta runtime

Periksa arsitektur perangkat:

```sh
uname -m
```

Hasilnya harus `aarch64`. Wrapper ini tidak mendukung perangkat Android 32-bit atau `x86_64`.

## Instalasi

Jalankan perintah berikut di Termux:

```sh
pkg update && pkg install -y git
git clone https://github.com/depapranata26/Claudefortermux.git
cd Claudefortermux
bash install.sh
```

Installer mengajukan dua pertanyaan:

1. `Fresh Termux?`: pilih `Y` pada Termux baru. Pilih `n` bila Anda ingin mempertahankan konfigurasi paket di Termux yang sudah digunakan.
2. `Install recommended packages?`: pilih `Y` untuk memasang alat yang umum dipakai Claude Code seperti `git`, `python`, `clang`, dan `openssh`.

Setelah selesai, tutup dan buka sesi Termux baru, lalu jalankan:

```sh
claude
```

Pada penggunaan pertama, selesaikan proses masuk akun Claude yang tampil di terminal.

## Cara Kerja

Installer akan:

- Memasang `glibc-runner` dan `patchelf-glibc` dari repositori Termux.
- Mengunduh binary Claude Code `linux-arm64` dari server rilis resmi Anthropic.
- Memverifikasi SHA-256 binary terhadap manifest rilis resmi.
- Mem-patch interpreter binary ke glibc Termux.
- Menjalankan smoke test sebelum binary dipakai.
- Membuat perintah `claude` di `$PREFIX/bin/claude`.

Data Claude tetap berada pada lokasi standar `~/.claude` dan `~/.claude.json`.

## Pembaruan

Wrapper memeriksa pembaruan sekali setiap 24 jam saat `claude` dijalankan. Pembaruan baru hanya dipakai setelah checksum dan smoke test berhasil.

Untuk memeriksa pembaruan sekarang:

```sh
claude --update-now
```

Wrapper menyimpan rilis sebelumnya sehingga dapat kembali memakai versi yang masih berfungsi apabila rilis terbaru bermasalah dengan filter syscall Android.

## Freemodel untuk Claude Code

Freemodel menyediakan route khusus Anthropic untuk Claude Code. Jangan gunakan endpoint OpenAI `https://api.freemodel.dev/v1`, karena endpoint tersebut tidak memiliki API Anthropic `/v1/messages`.

Tambahkan konfigurasi berikut ke `~/.bashrc`, lalu ganti `YOUR_API_KEY` dengan API key Freemodel Anda:

```sh
export ANTHROPIC_API_KEY="YOUR_API_KEY"
export ANTHROPIC_BASE_URL="https://cc.freemodel.dev"
export ANTHROPIC_MODEL="claude-sonnet-4-6"
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
```

Aktifkan konfigurasi pada shell saat ini dan jalankan Claude:

```sh
source ~/.bashrc
claude
```

Periksa koneksi dengan:

```sh
claude -p --model claude-sonnet-4-6 "Balas tepat: PING"
```

Jangan menaruh API key di repository, `CLAUDE.md`, tangkapan layar, atau file konfigurasi proyek yang ikut di-commit.

## Migrasi dari Instalasi npm

Jika sebelumnya memasang Claude Code dengan `npm install -g @anthropic-ai/claude-code`, gunakan skrip migrasi berikut dari folder repository:

```sh
bash migrate.sh
```

Skrip tersebut mencadangkan konfigurasi Claude sebelum mengganti launcher. Jangan menghapus `~/.claude` karena folder ini berisi sesi, autentikasi, agen, dan pengaturan Anda.

## Pemecahan Masalah

Pastikan versi dan launcher terdeteksi:

```sh
command -v claude
claude --version
```

Jika binary terbaru gagal berjalan pada Android, jalankan ulang `claude`. Wrapper akan melewati versi yang crash dan memilih versi tersimpan yang telah lolos smoke test. Untuk masalah instalasi, jalankan ulang `bash install.sh` dari sesi Termux biasa, bukan dari dalam sesi Claude Code.

Pesan `Cannot read directory "/": EACCES` dapat muncul di Android karena pembatasan direktori root. Pesan ini tidak mengganggu Claude apabila `claude --version` menghasilkan versi dengan exit code `0`.

## Lisensi

Lisensi wrapper dan dokumentasi ini tercantum dalam [LICENSE](LICENSE). Claude Code merupakan perangkat lunak terpisah dengan lisensi dan ketentuan Anthropic sendiri.
