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

## Konteks repositori & validasi

- **Jika dijalankan di repo `ifanferdi/portfolio-content`**: workspace saat ini adalah repo konten. Edit `content/` langsung di branch kerja atau lokal, dan jalankan validasi lokal jika repo aplikasi (`apps/client`) tersedia; jika tidak, verifikasi melalui check PR / workflow rilis setelah push.
- **Jika dijalankan di repo `portofolio/client`**: siapkan perubahan pada checkout lokal `ifanferdi/portfolio-content` dan jalankan validator lokal dari `apps/client` sesuai SOP.

Simpan draft secara lokal. Setelah mengirim draft, gunakan kotak konfirmasi sesuai SOP agar pemilik bisa memilih push ke `main`, push ke branch kerja dan buka PR, atau meminta revisi lewat teks bebas. Tunggu persetujuan untuk versi draft dan tujuan push tersebut.

Jika push langsung ke `main` disetujui, orchestrator memanggil agent lain untuk memvalidasi produksi setelah push. Berikan SHA dan daftar halaman serta aset yang terdampak. Laporkan hasil validasi independen sebelum menyatakan rilis selesai.
