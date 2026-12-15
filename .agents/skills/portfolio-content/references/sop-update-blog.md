---
type: sop
status: active
date: 2026-12-14
---

# SOP update Blog

Untuk draft, persetujuan, push, dan verifikasi rilis, ikuti [[4. sop-update-portfolio-content|SOP update portfolio-content]].

Gunakan [[3. sop-konten-blog|SOP konten Blog]] untuk menyiapkan isi dari brief. Simpan setiap artikel di `content/articles/<slug>.md`. Gunakan frontmatter JSON dengan field `slug`, `title`, `summary`, `categorySlug`, `publishedAt`, dan `projectSlugs`. Isi artikel dan referensi gambar berada di body Markdown. Kategori tetap disimpan di `content.json`.

- Pertahankan urutan slug yang sudah ada dalam `blog.articleSlugs`. Tambahkan slug artikel baru di awal daftar, kecuali pemilik meminta posisi lain. Daftar ini menentukan urutan arsip, bukan urutan homepage.
- Periksa kecocokan nama file dan slug frontmatter, kategori yang terdaftar, tanggal publikasi, relasi ke Project yang ada, Markdown, dan referensi gambar di `assets/`.
- Homepage otomatis menampilkan tiga artikel dengan `publishedAt` terbaru. Artikel bertanggal sama diurutkan berdasarkan slug menaik. Artikel dengan tanggal publikasi mendatang tidak tersedia di halaman publik sampai rilis dilakukan setelah tanggal tersebut.
- Sebelum mengganti slug atau menarik artikel, tunjukkan URL publik dan relasi yang terdampak. Setelah rilis, periksa kartu homepage, arsip `/blogs`, filter kategori, halaman detail, gambar, dan tautan Project terkait.
