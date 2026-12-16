---
type: sop
status: active
date: 2026-12-14
---

# SOP update teknologi

Untuk draft, persetujuan, push, dan verifikasi rilis, ikuti [[4. sop-update-portfolio-content|SOP update portfolio-content]].

Edit daftar `technologies` di `content/content.json`. Gunakan URL HTTPS ikon dari CDN resmi atau sumber resmi teknologi tersebut. Jangan simpan ikon teknologi sebagai aset lokal.

- `technologyGroups` mengatur urutan grup di homepage. Pertahankan urutan grup UI dan urutkan setiap `technologyIds` sesuai registry; setiap ID harus terdaftar dan hanya muncul sekali. Masukkan teknologi yang belum memiliki grup ke `Other`.

- Urutan array menentukan urutan Tech Stack yang ditampilkan. Tambahkan teknologi baru di awal daftar. Saat mengedit entri, pertahankan posisinya. Jangan menambahkan field `order`.
- Cocokkan ID, nama tampil, dan URL ikon dengan konvensi yang ada. Pastikan URL ikon dapat diakses. Pertahankan ID ketika hanya nama atau ikon yang berubah.
- Sebelum mengganti ID atau menghapus teknologi, cari dan laporkan referensinya pada Project.
- Setelah rilis, cek label dan ikon di Tech Stack dan tampilan proyek yang terkait.
