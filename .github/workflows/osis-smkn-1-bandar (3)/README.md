# OSIS SMKN 1 BANDAR - Portal Manajemen Terpadu

Aplikasi portal web modern untuk manajemen kegiatan, keuangan, absensi rapat, piket harian, voting, dan aspirasi anggota **OSIS SMKN 1 Bandar**. Aplikasi ini dilengkapi dengan dashboard interaktif multi-role untuk memudahkan koordinasi pengurus dan anggota OSIS.

---

## 🚀 Fitur Utama

-   **Dashboard Terpadu**: Statistik ringkas kas, pengumuman terbaru, dan pendaftaran cepat kegiatan.
-   **Manajemen Kegiatan (Proker)**: Daftar program kerja OSIS, pendaftaran peserta kegiatan secara real-time, dan status penyelesaian tugas.
-   **Sistem Notulensi Rapat**: Pencatatan risalah atau hasil rapat secara digital yang rapi dan terorganisir.
-   **Piket Mandiri**: Jadwal piket harian harian dengan sistem checklist pekerjaan dan histori pelaporan.
-   **Pencatatan Keuangan (Kas)**: Kelola arus kas masuk dan keluar secara langsung dengan transparansi penuh.
-   **Absensi Rapat Pengurus**: Sistem absensi peserta rapat yang mudah digunakan dengan tanda tangan digital langsung.
-   **Sistem Aspirasi & Voting**: Saluran komunikasi aspirasi siswa serta integrasi voting pemungutan suara untuk keputusan organisasi yang demokratis.

---

## 🛠️ Teknologi yang Digunakan

-   **Frontend**: React (v19) & TypeScript
-   **Styling**: Tailwind CSS untuk tampilan modern, responsif, dan elegan
-   **Animasi**: Framer Motion (`motion`) untuk transisi antar halaman yang halus
-   **Icons**: Lucide React
-   **Build Tool**: Vite

---

## 💻 Cara Menjalankan Aplikasi di Lokal

### Prasyarat

Pastikan Anda memiliki [Node.js](https://nodejs.org/) (versi 18 ke atas disarankan) terinstal di komputer Anda.

### Langkah-langkah Penginstalan

1.  **Clone Repositori**:
    ```bash
    git clone https://github.com/USERNAME/NAMA_REPOSITORI.git
    cd NAMA_REPOSITORI
    ```

2.  **Instal Dependensi**:
    ```bash
    npm install
    ```

3.  **Jalankan Mode Pengembangan (Development)**:
    ```bash
    npm run dev
    ```
    Aplikasi akan berjalan di alamat `http://localhost:3000`.

4.  **Membangun untuk Produksi (Build)**:
    ```bash
    npm run build
    ```
    Hasil build siap pakai akan disimpan di folder `dist/`.

---

## 📂 Struktur Folder Proyek

```text
├── assets/             # Aset gambar atau logo statis
├── src/
│   ├── components/     # Komponen view utama (Dashboard, Absensi, Piket, dll.)
│   ├── App.tsx         # File router & induk layout utama
│   ├── main.tsx        # File entry point React
│   └── index.css       # Konfigurasi Tailwind CSS global
├── package.json        # Pengaturan dependensi & script build
└── vite.config.ts      # Konfigurasi Vite
```

---

*Dikembangkan untuk memberikan kemudahan manajemen organisasi bagi seluruh pengurus dan anggota OSIS SMKN 1 Bandar.*
