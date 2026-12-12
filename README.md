# 🏔️ Tapaleuk.id — Ekspedisi & Trip Gunung Indonesia

**Tapaleuk.id** adalah platform web modern untuk layanan kurasi ekspedisi pendakian gunung, *Open Trip*, dan *Private Expedition* di seluruh Nusantara. Website ini dirancang dengan estetika *Framed Modern Minimalist* (perpaduan warna *Sage Green*, *Deep Forest*, dan aksen *Lime*) yang responsif serta terintegrasi langsung dengan sistem pemesanan otomatis via **WhatsApp**.

## ✨ Fitur Utama

* **🧭 Kurasi Destinasi & Filter Wilayah:**
  * Menampilkan daftar gunung ikonik Indonesia lengkap dengan ketinggian (MDPL), lokasi, durasi pendakian, dan estimasi biaya.
  * **Filter Kategori Dinamis:** Filter instan berdasarkan **Semua Gunung**, **Seven Summits Indonesia** (terurut dari #1 hingga #7), **Pulau Jawa**, **Bali & Nusa Tenggara**, serta **Sumatera & Timur**.
  * Penanganan otomatis status **Coming Soon** (menempatkan destinasi mendatang di bagian bawah pada filter umum, dan berurutan sesuai peringkat saat filter *Seven Summits* aktif).

* **🖼️ Multi-Image Card Slider & Lightbox Interaktif:**
  * Setiap kartu gunung dilengkapi *slider* foto interaktif dengan indikator *dots* dan dukungan gestur *swipe* pada perangkat layar sentuh.
  * **Lightbox Preview Layar Penuh:** Pengunjung dapat memperbesar foto gunung, melihat keterangan detail, berpindah antar-slide menggunakan tombol panah maupun keyboard (`ArrowLeft`, `ArrowRight`, `Escape`), dan langsung melakukan *booking* dari tampilan *lightbox*.

* **💬 Sistem Booking & Konsultasi WhatsApp Otomatis:**
  * **Modal Reservasi Cerdas:** Formulir pemesanan interaktif (Nama Pendaki, Tanggal Rencana otomatis *default* H+14, Jumlah Peserta, dan Catatan Tambahan) yang secara otomatis menyusun pesan terstruktur lengkap dengan emoji dan langsung mengarahkannya ke WhatsApp Admin.
  * **Tombol Chat Langsung & Floating WA:** Memudahkan calon pendaki berkonsultasi jadwal *Open Trip*, promo grup *Private Expedition*, maupun mendaftar *waiting list* trip *Coming Soon*.

* **✨ Animasi Halus & Responsif:**
  * Dilengkapi animasi *hero zoom*, *scroll reveal* bertahap menggunakan `IntersectionObserver`, *glassmorphic pill navbar* yang beradaptasi saat di-scroll, serta notifikasi *toast* kustom.

## 🛠️ Teknologi yang Digunakan

* **Struktur & Markup:** HTML5
* **Styling & UI:** [Tailwind CSS](https://tailwindcss.com/) (via CDN) & Custom CSS Keyframes
* **Ikon & Tipografi:** [Lucide Icons](https://lucide.dev/) & Google Fonts (*Plus Jakarta Sans*)
* **Interaktivitas:** Vanilla JavaScript (DOM Manipulation, `IntersectionObserver`, Touch Events, URL Encoding untuk WhatsApp API)
* **Media Hosting:** Google Drive Image Thumbnail API dengan sistem *fallback* otomatis.

## 📂 Struktur Proyek

Karena dirancang dengan arsitektur *Single-File Web Application*, seluruh antarmuka, konfigurasi gaya, dan logika JavaScript berada dalam satu file utama:

```text
tapaleuk-id/
├── index.html      # File utama website (Struktur HTML, Konfigurasi Tailwind, Animasi CSS, & Logika JS)
└── README.md       # Dokumentasi proyek
```

## 🚀 Cara Menjalankan & Konfigurasi

1. **Unduh atau Clone Repositori:**
   ```bash
   git clone https://github.com/username/tapaleuk-id.git
   cd tapaleuk-id
   ```

2. **Konfigurasi Nomor WhatsApp Admin:**
   Buka file `index.html` dan ubah nomor tujuan WhatsApp pada konstanta `ADMIN_WA_NUMBER` di bagian tag `<script>` (gunakan format kode negara `62` tanpa tanda `+`):
   ```javascript
   // Ganti nomor WhatsApp tujuan di sini (gunakan kode negara 62 tanpa tanda +)
   const ADMIN_WA_NUMBER = "6289687873722";
   ```

3. **Jalankan Aplikasi:**
   * Buka file `index.html` secara langsung melalui peramban modern (Chrome, Edge, Firefox, Safari).
   * Atau jalankan menggunakan server lokal seperti ekstensi **Live Server** di Visual Studio Code.

## 🏔️ Daftar Destinasi yang Tercakup

* **Seven Summits Indonesia:** Carstensz Pyramid (4.884 MDPL), Gunung Kerinci (3.805 MDPL), Gunung Rinjani (3.726 MDPL), Gunung Semeru (3.676 MDPL), Gunung Latimojong (3.478 MDPL), Gunung Binaiya (3.027 MDPL), dan Gunung Bukit Raya (2.278 MDPL).
* **Destinasi Populer Lainnya:** Gunung Merbabu (3.145 MDPL), Gunung Sindoro (3.153 MDPL), Gunung Prau (2.590 MDPL), dan Gunung Agung (3.142 MDPL).

## 📄 Lisensi & Hak Cipta

© 2026 **Tapaleuk.id Nusantara Expedition**. Seluruh foto, dokumentasi lapangan, dan media visual di dalam website ini dilindungi hak cipta dan dilarang disebarluaskan tanpa izin tertulis.