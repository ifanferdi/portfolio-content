---
name: portfolio-content
description: Siapkan, ubah, hapus, atau publikasikan data di repo ifanferdi/portfolio-content. Gunakan untuk Project, Blog, profil, pengalaman, teknologi, kontak, dan aset.
---

# Update portfolio content

Skill ini dapat digunakan baik langsung di repositori `ifanferdi/portfolio-content` maupun dari repositori aplikasi (`portofolio/client`).

Baca [SOP update portfolio-content](references/sop-update-portfolio-content.md) sebelum menyiapkan draft. SOP itu mengatur validasi, persetujuan, push, dan pemeriksaan rilis.

Baca panduan untuk setiap jenis data yang terdampak. Gabungkan perubahan terkait dalam satu draft.

| Jenis data | Panduan |
| --- | --- |
| Profil, tautan sosial, portrait, atau CV | [Profil](references/sop-update-profil.md) |
| Riwayat pekerjaan atau kontribusi | [Pengalaman](references/sop-update-pengalaman.md) |
| Tech Stack atau ikon teknologi | [Teknologi](references/sop-update-teknologi.md) |
| Email, WhatsApp, atau teks Contact | [Kontak](references/sop-update-kontak.md) |
| Project, galeri, atau kurasi Project | [Project](references/sop-update-project.md) |
| Artikel, kategori, atau kurasi Blog | [Blog](references/sop-update-blog.md) |
| Tambah, ganti, pindah, atau hapus berkas media | [Aset](references/sop-update-aset.md) |

## Dua bahasa

Setiap perubahan konten disiapkan dalam bahasa Indonesia dan Inggris, lalu digabung ke dalam satu draft untuk pemilik. Jangan menanyakan bahasa untuk tiap perubahan. Kalau pemilik hanya mengirim teks dalam satu bahasa, susun versi bahasa lain yang natural dan tampilkan keduanya berdampingan.

- Teks Inggris berada di konten dasar: field `content/content.json`, body `content/articles/<slug>.md`, dan `media` pada galeri. Teks Indonesia berada di `content/localizations.json`, dengan body artikel di `content/localizations/articles/<slug>/id.md`.
- Draft dua bahasa boleh disiapkan di `drafts/<tiket>/` atau sebagai salinan kerja lokal di `content/` yang belum di-commit. Draft yang belum disetujui tidak boleh di-commit atau dipush. File `content/localizations.json` yang masih untracked dan berisi status `draft` adalah draft review yang sah; biarkan di lokal, jangan hapus, dan jangan commit sebelum disetujui.
- Setiap locale dirilis sendiri. Teks Indonesia yang sudah `ready` boleh dirilis saat versi Inggris belum siap, dan teks Inggris dari base tetap tayang saat versi Indonesia masih `draft`. Menyiapkan atau mereview dua versi tidak berarti keduanya harus terbit bersamaan.
- Jangan menambahkan entri `en` berstatus `draft` atau `withdrawn` hanya untuk menandai terjemahan Inggris yang belum selesai. Entri seperti itu menyembunyikan teks Inggris yang sudah publik pada client yang mendukung overlay. Menarik atau mengganti versi Inggris adalah keputusan terpisah dengan persetujuan sendiri.
- Penulis konten yang menentukan kapan sebuah perubahan perlu review lintas bahasa dan penanda mana yang dipakai. Marker review tidak menghambat rilis.
- Slug, ID, tanggal, urutan arsip, `technologyIds`, URL, relasi `projectSlugs`, nama aset, dan urutan galeri dipakai bersama. Jangan diterjemahkan, diduplikasi, atau diubah per bahasa.

Aturan status, identitas, dan pemisahan output publik ada di [kontrak sumber dua bahasa](../../../docs/bilingual-source-contract.md). Langkah penyusunan, pemeriksaan konsistensi antar bahasa, alt text per bahasa, dan marker review ada di SOP.

## Konteks repositori & validasi

- **Jika dijalankan di repo `ifanferdi/portfolio-content`**: workspace saat ini adalah repo konten. Edit `content/` langsung di branch kerja atau lokal, dan jalankan validasi lokal jika repo aplikasi (`apps/client`) tersedia; jika tidak, verifikasi melalui check PR / workflow rilis setelah push.
- **Jika dijalankan di repo `portofolio/client`**: siapkan perubahan pada checkout lokal `ifanferdi/portfolio-content` dan jalankan validator lokal dari `apps/client` sesuai SOP.

Simpan draft secara lokal. Setelah mengirim draft, gunakan kotak konfirmasi sesuai SOP agar pemilik bisa memilih push ke `main`, push ke branch kerja dan buka PR, atau meminta revisi lewat teks bebas. Tunggu persetujuan untuk versi draft dan tujuan push tersebut.

Jika push langsung ke `main` disetujui, orchestrator memanggil agent lain untuk memvalidasi produksi setelah push. Berikan SHA, daftar halaman dan aset yang terdampak, serta bahasa yang dirilis dan yang masih draft atau withdrawn. Laporkan hasil validasi independen sebelum menyatakan rilis selesai.
