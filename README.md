# 🛠️ MitraBangun POS | Aplikasi Kasir Toko Bangunan Premium

Aplikasi Point of Sale (POS) & inventaris material bangunan digital modern yang dirancang khusus untuk toko bangunan (UMKM). UI dikembangkan dengan inspirasi **Dribbble Design** premium menggunakan **Vue.js 3**, **Vite**, dan **Vanilla CSS custom design tokens**.

Sistem ini memiliki tata letak responsif, audio feedback digital, dan simulator pemindai barcode untuk mempermudah operasional logistik gudang.

---

## 🎨 Visual Preview & Premium Aesthetics
* **Industrial Color Palette**: Kombinasi warna slate charcoal dengan aksen tembaga / hardwood orange (`#f25c05`) untuk menonjolkan nuansa kokoh, baja, dan material konstruksi.
* **Modern Sidebar Layout**: Sidebar navigasi kiri bergaya gelap dengan detail *glassmorphic sheet overlay* untuk panel checkout.
* **Responsive Thermal Bill Ticket**: Layout virtual struk kasir berbasis font thermal *Courier* dengan pembatas putus-putus (*dashed line ticket*) yang dinamis.
* **High Contrast Tables**: Tabel daftar inventaris dengan label status stok kritis (merah), tipis (kuning), dan aman (hijau).

---

## 🚀 Fitur Utama (Core Features)

1. **Terminal Kasir POS (Point of Sale)**:
   * **Katalog Berbasis Kategori**: Filter material instan (Semen, Besi, Kayu, Sanitasi, Kelistrikan, Cat) dengan filter pencarian responsif.
   * **Custom Material Pad**: Input material curah manual untuk bahan tanpa barcode (misal: pasir per-rit, batu kali, jasa angkut).
   * **Multi-Payment Option**: Mendukung Tunai (dilengkapi kalkulator kembalian otomatis), QRIS Instan Dinamis, Transfer Bank, dan **Kredit Tempo** (jatuh tempo pembayaran proyek).
   * **Diskon & Pajak (PPN 11%)**: Kalkulasi PPN 11% standard Indonesia dan diskon persentase langsung.

2. **Web Audio API Sound Engine (Tanpa Asset Audio)**:
   * **Sound Scanner Beep**: Nada pendek frekuensi tinggi (`1200Hz`) saat barang berhasil masuk keranjang atau dipindai.
   * **Sound Cashier Cha-Ching**: Kunci nada arpeggio (`880Hz` -> `1320Hz`) kepuasan finansial ketika transaksi tersimpan.
   * **Sound Error Alarm**: Nada ganda frekuensi rendah (`220Hz` -> `180Hz`) jika terjadi kegagalan input (stok habis/uang kurang).

3. **Simulator Barcode Scanner**:
   * **Interactive Barcode Simulator**: Klik tombol **'PINDAI RANDOM'** di navbar untuk menyimulasikan pemindaian laser fisik pada material acak.
   * **Barcode Keypad Input**: Ketik nomor barcode barang (seperti `899123456001` untuk Semen Tiga Roda) di kolom pencarian lalu tekan `Enter` untuk menginput langsung dengan bunyi sensor bip.

4. **Inventaris Gudang & Persediaan**:
   * **Status Kritis**: Label penanda otomatis jika stok barang di bawah 10 unit.
   * **Daftarkan Barang Baru**: Modal interaktif untuk registrasi material baru (barcode, nama, harga, stok awal, kategori, satuan unit, dan ikon).

5. **Log Transaksi & Cetak Struk**:
   * **Riwayat Invoice Penjualan**: Rekapan transaksi lunas maupun tempo secara lengkap.
   * **Nota Printer Preview**: Klik ikon cetak di setiap baris transaksi untuk menampilkan virtual receipt yang dapat dicetak langsung ke printer kasir termal lewat dialog browser.

6. **Dashboard Analitik**:
   * **KPI Indicators**: Widget data omset, jumlah struk terjual, volume barang keluar, dan item kritis.
   * **Custom SVG Bar Charts**: Grafik batang interaktif untuk omset mingguan dan grafik progress bar untuk persentase kategori material terlaris.

---

## ⚙️ Petunjuk Pemasangan (Setup Instructions)

### 1. Prasyarat (Prerequisites)
Pastikan Anda sudah menginstal [Node.js](https://nodejs.org/) (versi 18 ke atas disarankan) di komputer Anda.

### 2. Instalasi Dependensi
Jalankan perintah berikut di folder root workspace (`website umkm/kasir`) untuk mengunduh modul Vue dan ikon Lucide:
```powershell
npm install
npm install @lucide/vue
```

### 3. Menjalankan Server Pengembangan (Dev Mode)
Jalankan server lokal dengan hot-reload otomatis:
```powershell
npm run dev
```
Setelah server berjalan, buka peramban Anda di alamat:
🔗 **`http://localhost:5173/`**

### 4. Build untuk Produksi
Untuk mengompilasi aplikasi menjadi berkas statis siap pakai di hosting:
```powershell
npm run build
```

---

## 📦 Struktur Berkas Project

```bash
kasir/
├── public/
│   ├── building_materials_hero.png  # Graphic 3D premium Toko Bangunan
│   └── favicon.svg                  # Favicon logo kasir
├── src/
│   ├── assets/                      # Aset gambar lokal
│   ├── components/                  # File komponen Vue penunjang
│   ├── App.vue                      # Kode utama terminal POS & logika state
│   ├── main.js                      # Entry point inisialisasi Vue
│   └── style.css                    # Custom CSS tokens & light/dark theme variables
├── index.html                       # Berkas HTML utama & SEO Title tag
├── package.json                     # Konfigurasi dependensi project
└── README.md                        # Panduan operasional kasir (File ini)
```

---

> [!TIP]
> **Simulasi Terbaik**: Untuk presentasi interaktif yang maksimal, nyalakan volume speaker komputer Anda agar terdengar audio bip sensor kasir dan arpeggio pembayaran kas setiap kali melakukan checkout atau peminiaian material bangunan!
