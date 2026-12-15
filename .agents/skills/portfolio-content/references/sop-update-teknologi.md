---
type: sop
status: active
date: 2026-12-14
---

# SOP update teknologi

Untuk draft, persetujuan, push, dan verifikasi rilis, ikuti [[4. sop-update-portfolio-content|SOP update portfolio-content]].

Edit daftar `technologies` di `content/content.json`. Simpan ikon yang dibutuhkan di `content/assets/technology/` sesuai [[11. sop-update-aset]].

- Urutan array menentukan urutan Tech Stack yang ditampilkan. Tambahkan teknologi baru di awal daftar. Saat mengedit entri, pertahankan posisinya. Jangan menambahkan field `order`.
- Cocokkan ID, nama tampil, dan path ikon dengan konvensi yang ada. Pertahankan ID ketika hanya nama atau ikon yang berubah.
- Sebelum mengganti ID atau menghapus teknologi, cari dan laporkan referensinya pada Project.
- Setelah rilis, cek label dan ikon di Tech Stack dan tampilan proyek yang terkait.
