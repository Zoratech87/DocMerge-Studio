# 📄 DocMerge Studio

**DocMerge Studio** adalah aplikasi web statis (*client-side*) untuk menggabungkan berbagai dokumen (**PDF, Gambar, dan Teks**) menjadi satu file **PDF multi-halaman** atau **Gambar Panjang (`.png`)** lengkap dengan **keterangan gambar otomatis**, penomoran halaman, dan pratinjau instan.

🔗 **Live Demo:** [zoratech87.github.io/DocMerge-Studio](https://zoratech87.github.io/DocMerge-Studio/)

---

## ✨ Fitur Utama

- **Dukungan Multi-Format**: Gabungkan file **PDF**, **Gambar** (`JPG`, `PNG`, `WEBP`), dan **Teks** (`.TXT`) dalam satu kali proses.
- **Keterangan Gambar Otomatis**: Tambahkan deskripsi pada setiap gambar dan atur posisinya agar dicetak rapi **Di Atas Gambar** atau **Di Bawah Gambar**.
- **Putar Gambar 90°**: Sesuaikan orientasi gambar yang miring langsung dari daftar file sebelum digabungkan.
- **Atur Urutan Mudah**: Mendukung *drag-and-drop* serta tombol naik/turun yang ramah pengguna ponsel (*mobile-friendly*), lengkap dengan penghitung total file dan halaman serta tombol *Hapus Semua*.
- **Pengaturan Output Fleksibel**:
  - Format: **Dokumen PDF (`.pdf`)** multi-halaman atau **Gambar Panjang (`.png`)**.
  - Ukuran Kertas: **A4 (Standar)** atau **Letter (US)**.
  - **Nomor Halaman Otomatis**: Opsi menampilkan format `"Halaman X dari Y"` di bagian bawah halaman.
  - **Nama File Kustom**: Ubah nama file hasil sesuai kebutuhan sebelum mengunduh.
- **Pratinjau & Unduh Ulang**: Lihat hasil gabungan langsung di browser melalui fitur **Pratinjau** dan unduh ulang kapan saja tanpa memproses ulang.
- **100% Privat & Aman**: Seluruh proses dijalankan langsung secara lokal di browser tanpa mengunggah file ke server mana pun.

---

## 🚀 Cara Penggunaan

1. Buka [DocMerge Studio](https://zoratech87.github.io/DocMerge-Studio/).
2. Klik area unggah atau seret (*drag-and-drop*) file `PDF`, `JPG`, `PNG`, `WEBP`, atau `TXT` ke halaman.
3. Atur urutan file, putar gambar (jika perlu), dan tambahkan keterangan pada masing-masing gambar.
4. Sesuaikan **Pengaturan Hasil** (nama file, format output, ukuran kertas, posisi keterangan, dan nomor halaman).
5. Klik **Gabungkan & Unduh Sekarang**, lalu cek hasilnya melalui tombol **Pratinjau** atau **Unduh Ulang**.

---

## 🛠️ Teknologi yang Digunakan

- **HTML, CSS, & JavaScript** (Static Web App)
- **[pdf-lib](https://pdf-lib.js.org/)** — Pembuatan dan penggabungan dokumen PDF di sisi klien
- **[PDF.js](https://mozilla.github.io/pdf.js/)** — Rendering dan pemrosesan halaman PDF di browser
- **GitHub Pages** — Hosting aplikasi statis

---

## 📄 Lisensi

Proyek ini dibuat untuk mempermudah pengelolaan dokumen secara cepat, gratis, dan aman langsung dari perangkat Anda.
