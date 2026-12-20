# Manajemen Bengkel Pro v1.0

Aplikasi kasir dan manajemen bengkel motor desktop untuk **Windows** — **tinggal install dan langsung jalan**, tanpa perlu install Laragon, XAMPP, MySQL, atau Python. Database otomatis tersimpan lokal di masing-masing komputer sebagai file `bengkel.db`.

[https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square]
[https://img.shields.io/badge/Release-v1.0.0-22c55e?style=flat-square]
[https://img.shields.io/badge/Database-SQLite%20Offline-0f172a?style=flat-square]
[https://img.shields.io/badge/UI-CustomTkinter%20Dark%20%2F%20Light-3b82f6?style=flat-square]

---

## Download & Tautan Penting

- **Download Installer (`.exe`):** [Releases v1.0.0 — Setup_ManajemenBengkelPro_v1.0.exe](https://github.com/tukanghackskm-prog/manajemen-bengkel-pro/releases/tag/v1.0.0)
- **Repository GitHub:** [github.com/tukanghackskm-prog/manajemen-bengkel-pro](https://github.com/tukanghackskm-prog/manajemen-bengkel-pro)
- **Bantuan / CS (WhatsApp):** [0812-5664-5166](https://wa.me/6281256645166)

---

## Review & Nilai Jual Aplikasi

**Cocok untuk siapa?**
Bengkel motor kecil–menengah yang membutuhkan pencatatan kasir rapi, manajemen stok sparepart, dan perhitungan gaji harian mekanik secara otomatis tanpa biaya langganan server bulanan.

### Kelebihan Utama
- **Zero Setup (100% Standalone):** Cukup jalankan `Setup_ManajemenBengkelPro_v1.0.exe`, otomatis mendapatkan shortcut Desktop berlogo, Start Menu, dan Uninstaller Windows.
- **100% Offline & Data Aman Terpisah:** Setiap komputer membuat file `bengkel.db` sendiri — tetap berjalan lancar walau internet mati, dan data antar bengkel tidak saling terhubung.
- **Model Bisnis Bengkel Nyata:** Memisahkan **Jasa Mekanik**, **Biaya Bengkel / Bahan**, dan **Penjualan Sparepart** sehingga perhitungan Dompet Mekanik lebih adil dan akurat.
- **Siap Operasional Kasir Cepat:** Mendukung scanner barcode USB/wireless, shortcut keyboard (`F2`, `F5`, `F9`), dan cetak nota thermal.

### Catatan & Batasan Saat Ini
- **Khusus Windows Desktop (Single-PC):** Belum tersedia versi Web/Mobile maupun sinkronisasi antar beberapa laptop sekaligus.
- **Windows SmartScreen:** Karena installer belum menggunakan sertifikat *code signing* berbayar, saat pertama dibuka Windows mungkin menampilkan peringatan *"Windows protected your PC"*.
- **Ganti Sandi v1.0:** Belum ada menu *Ganti Sandi* langsung di halaman Pengaturan; pergantian sandi saat ini dilakukan melalui **Kode Pemulihan → Lupa Sandi?**.

---

## Daftar Fitur Lengkap

### 1. 7 Jenis Layanan Fleksibel (Berbasis OOP)
1. **Servis Ringan** — jasa standar perawatan rutin.
2. **Servis Berat** — jasa pengerjaan + biaya bengkel/bahan terpisah.
3. **Ganti Sparepart** — hitung jasa otomatis berdasarkan jumlah item barang + potong stok.
4. **Jasa Pasang (Barang Sendiri)** — khusus jasa pemasangan tanpa memotong stok bengkel.
5. **Cuci Motor** — layanan cepat tanpa sparepart, langsung masuk rekap Dompet Mekanik.
6. **Beli Sparepart Langsung** — transaksi penjualan barang tanpa biaya jasa.
7. **Custom / Ketik Sendiri** — ketik nama layanan bebas (mis. *Servis Karbu*) dengan pemisahan **Jasa Mekanik** vs **Biaya Bengkel / Bahan**.

### 2. Mekanik & Dompet Mekanik (Khusus Admin)
- Kelola data mekanik aktif/nonaktif dan persentase komisi (default `100%` dari biaya jasa).
- **Dompet Mekanik** hanya menghitung transaksi berstatus **Selesai** (transaksi *Dibatalkan* dan biaya bengkel/sparepart tidak ikut terhitung).
- Rekap tampil langsung di menu **Laporan** dan **Sheet 2** saat export ke Excel (`.xlsx`).

### 3. Kasir Cepat & Manajemen Transaksi
- **Scan Barcode / Kode Barang (`F2`)** — mendukung scanner USB/wireless/HP; scan ulang barang yang sama otomatis menambah Qty `+1`.
- **Popup Cari Barang A–Z** + filter cepat pelanggan dan plat nomor.
- **Tombol Refresh (`F5`)** di setiap halaman untuk memuat ulang data terbaru.
- **Simpan Cepat (`F9`)**.
- **Metode Pembayaran:** **Cash**, **QRIS**, dan **Debit** dengan hitung kembalian otomatis secara langsung.
- **Catat Kasbon / Belum Lunas:** filter status pembayaran, ringkasan KPI di Dashboard, dan tombol tandai **Lunas**.
- **Batalkan Transaksi (Admin):** mengubah status ke *Dibatalkan* sekaligus **mengembalikan stok sparepart** secara otomatis.

### 4. Nota, Laporan & Backup
- **Print Nota Windows** dengan pilihan ukuran kertas **`Thermal 58mm`**, **`Thermal 80mm`**, dan **`A5`** (bisa langsung cetak ke printer atau *Save as PDF*).
- **Catatan Servis Berikutnya / KM** yang ikut tercetak di nota dan pesan WhatsApp.
- **Kirim Nota via WhatsApp** & salin teks nota sekali klik.
- **Riwayat Servis Pelanggan** lengkap beserta daftar sparepart yang pernah dipasang.
- **Export Laporan:** file **Excel (`.xlsx`) 2 sheet** (*Laporan Transaksi* + *Dompet Mekanik*) dan **CSV**.
- **Backup Database (`.sql`) 1 Klik** + tombol **Buka Folder Data (`bengkel.db`)**.

### 5. Keamanan & Tampilan
- **Mode Gelap / Mode Terang** modern yang tersimpan otomatis.
- **Enkripsi Password `PBKDF2-HMAC-SHA256`** (`120.000` iterasi + salt acak per akun) dengan verifikasi `hmac.compare_digest`.
- **Rate Limit Login:** 5x percobaan salah otomatis mengunci login sementara selama 15 detik.
- **Lupa Sandi? + Kode Pemulihan (`BGK-XXXX-XXXX`)** yang disimpan terenkripsi + tombol cadangan CS WhatsApp.

---

## Cara Instalasi

1. Buka halaman [Releases v1.0.0](https://github.com/tukanghackskm-prog/manajemen-bengkel-pro/releases/tag/v1.0.0).
2. Download file **`Setup_ManajemenBengkelPro_v1.0.exe`** di bagian **Assets**.
3. Jalankan installer → klik **Next → Install → Finish**.
4. Jika muncul popup *"Windows protected your PC"*, klik **More info → Run anyway**.

---

## Akun Login Awal

| Peran | Username | Password Default |
|---|---|---|
| **Admin (Pemilik)** | `admin` | `admin123` |
| **Kasir** | `kasir` | `kasir123` |

> **Catatan keamanan:** Sandi awal sama untuk semua instalasi baru, tetapi **data tiap komputer 100% terpisah** di file `bengkel.db` lokal masing-masing.

### Cara Ganti Sandi (v1.0)
1. Login sebagai `admin` → buka menu **Pengaturan → Keamanan & Kode Pemulihan**.
2. Klik **Buat Otomatis** → **Simpan Kode** *(simpan kode pemulihan yang tersalin di tempat aman)*.
3. **Logout**, lalu di halaman Login klik **`Lupa Sandi?`**.
4. Masukkan username (`admin` atau `kasir`), **Kode Pemulihan**, dan **Sandi Baru** → klik **Simpan Sandi Baru**.

---

## Arsitektur Teknis (4 Pilar OOP / PBO)

Dibangun menggunakan **Python + CustomTkinter + SQLite**, dikemas dengan **PyInstaller** dan **Inno Setup**:
- **Abstraction:** class abstrak `LayananBengkel(ABC)` dengan `@abstractmethod`.
- **Encapsulation:** atribut private (`__*`) dengan `@property` & validasi pada `User`, `Pelanggan`, `Mekanik`, dan `Sparepart`.
- **Inheritance:** 7 subclass layanan yang mewarisi `LayananBengkel`.
- **Polymorphism:** perhitungan `biaya_jasa`, `biaya_bengkel`, `estimasi_menit`, dan `garansi` berbeda di tiap jenis layanan.

---

## Rencana Pengembangan (Roadmap v1.1)
- [ ] Menu **Ganti Sandi Langsung** di dalam Pengaturan / Kelola Akun.
- [ ] Pencatatan **Pengeluaran Harian Bengkel** & rekap tutup kasir.
- [ ] Peringatan otomatis **Stok Menipis**.
- [ ] Kemungkinan versi **Web / Mobile (PWA)** opsional untuk pantau omzet dari HP.

---

## Bantuan & Dukungan

Ada kendala instalasi, pertanyaan penggunaan, atau permintaan fitur? Hubungi via WhatsApp: **[0812-5664-5166](https://wa.me/6281256645166)**.
