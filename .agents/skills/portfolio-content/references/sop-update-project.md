---
type: sop
status: active
date: 2026-12-14
---

# SOP update Project

Untuk draft, persetujuan, push, dan verifikasi rilis, ikuti [[4. sop-update-portfolio-content|SOP update portfolio-content]].

Gunakan [[2. sop-konten-project|SOP konten Project]] untuk menyiapkan isi dari brief. Simpan seluruh data Project dalam satu entri di `content/content.json`.

- Pertahankan posisi entri yang sudah ada di array `projects`. Tambahkan Project baru di awal array. Jangan menambahkan field angka `order`.
- Isi `publishedAt`, `overview`, `role`, `contributions`, `technologyIds`, tautan demo atau repo, dan galeri gambar berurutan pada entri Project. Periksa klaim peran, kontribusi, dan seluruh tautan.
- Sertakan tech stack dalam draft setiap Project baru. Isi `technologyIds` pada entri Project dengan minimal satu teknologi terverifikasi yang ID-nya terdaftar di `technologies`. Jika teknologi belum terdaftar, sertakan usulan penambahannya dalam draft yang sama sesuai [[7. sop-update-teknologi]]. Jika belum ada teknologi yang terverifikasi, minta konfirmasi pemilik sebelum mengajukan publikasi.
- Periksa kecocokan alt text, caption, aset, dan urutan gambar galeri sesuai [[11. sop-update-aset|SOP update aset]] (termasuk rasio screenshot). Artikel terkait berasal dari relasi `projectSlugs` pada artikel Blog.
- Homepage otomatis menampilkan lima Project terbit dengan `publishedAt` terbaru. Perubahan pada detail atau galeri Project lama tidak mengubah tanggal publikasinya.
- Setelah rilis, periksa kartu dan urutan di homepage, arsip `/projects`, halaman detail, teknologi, galeri, tautan, dan artikel terkait jika tersedia.
