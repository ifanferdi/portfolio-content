---
type: sop
status: active
date: 2026-12-14
---

# SOP update portfolio-content

Gunakan SOP ini bersama panduan per jenis data: [[5. sop-update-profil]], [[6. sop-update-pengalaman]], [[7. sop-update-teknologi]], [[8. sop-update-kontak]], [[9. sop-update-project]], [[10. sop-update-blog]], dan [[11. sop-update-aset]].

## Siapkan draft lokal

1. Gunakan repo publik `ifanferdi/portfolio-content`. Catat SHA `origin/main` yang menjadi dasar dan periksa struktur terbaru folder `content/`. Simpan draft dan aset yang belum disetujui di workspace lokal.
2. Pertahankan urutan Project dan Blog di arsip. Letakkan entri baru di awal urutan masing-masing. Untuk Blog, `blog.articleSlugs` menetapkan urutan arsip. Tambahkan slug baru di awal daftar. Jangan mengubah urutan konten lama saat menyuntingnya. Jangan menambahkan field angka `order`.
3. Homepage otomatis memilih lima Project dan tiga artikel Blog terbit terbaru dari `publishedAt`. Tanggal diurutkan menurun, lalu slug menaik untuk tanggal yang sama. Tidak ada daftar kurasi homepage yang perlu disunting.
4. Gunakan gaya bahasa yang kasual, natural, dan mudah dipahami sesuai bahasa kontennya: untuk bahasa Inggris gunakan gaya umum sehari-hari yang santai; untuk bahasa Indonesia gunakan gaya yang luwes dan tidak kaku/baku berlebihan.
5. Dalam draft untuk pemilik, tampilkan hanya entri atau field yang terdampak. Untuk tambahan, tampilkan konten baru. Untuk perubahan, tampilkan nilai lama dan baru pada field yang berubah. Untuk penghapusan, tunjukkan bagian yang akan dihapus dan lokasi penggantinya jika ada. Sertakan aset, sumber fakta, tautan, relasi, dan URL publik terdampak. Tandai input yang masih perlu dikonfirmasi. Gunakan seluruh sumber konten untuk validasi, lalu bagikan cuplikan yang diperlukan untuk meninjau perubahan.
6. Jalankan validator dari versi aplikasi pada `main`, yang digunakan workflow rilis. Catat SHA konten, SHA aplikasi, hasil validasi, dan manifest. Hentikan publikasi jika validasi gagal atau input wajib belum lengkap.

Contoh validasi lokal dari `apps/client`. Arahkan `CONTENT_SOURCE` ke folder `content/` pada checkout repo konten dan `CONTENT_SHA` ke SHA penuh revisi yang diuji. Untuk mencatat hasil terhadap SHA tertentu, jalankan dari checkout yang bersih pada SHA tersebut.

```sh
PORTFOLIO_PAGES_BASE_URL=/portfolio-media/ bun run content:prepare --source "$CONTENT_SOURCE" --revision "$CONTENT_SHA" --out "$(mktemp -d)"
```

Perintah ini membaca file dari checkout repo konten pada SHA yang diuji. Periksa JSON, frontmatter, slug, relasi, dan format serta keberadaan aset. Untuk mengulang batas tanggal publikasi yang tercatat di manifest, tambahkan `--published-through "$PUBLISHED_THROUGH"`. Gunakan nilai `publishedThrough` dari manifest rilis yang diuji. Perubahan artikel bertanggal mendatang memerlukan rilis setelah tanggalnya, karena jadwal publikasi otomatis tidak tersedia. Untuk rincian pipeline dan rilis, lihat [[apps/client/docs/9. portfolio-github-pages-vercel|Sumber konten Git dan rilis portofolio]].

Project disimpan lengkap di entri `projects` dalam `content.json`, termasuk ringkasan, overview, role, contributions, teknologi, tautan, tanggal publikasi, dan galeri. Artikel disimpan di `articles/<slug>.md`. Frontmatter JSON berisi `slug`, `title`, `summary`, `categorySlug`, `publishedAt`, dan `projectSlugs`. Body berisi isi dan referensi gambar.

## Minta persetujuan

Setelah mengirim draft, tampilkan kotak konfirmasi dengan judul **Publikasikan draft ini?** dan pilihan berikut.

- **Push ke branch main** — publikasikan revisi ini ke repo publik dan picu rilis otomatis.
- **Push ke branch kerja dan buka PR** — publikasikan revisi ini di branch kerja. Pemilik melakukan merge.
- **Minta revisi** — pemilik mengisi catatan lewat kolom teks bebas. Kirim draft baru dan tampilkan kembali kotak konfirmasi.

Jika kotak konfirmasi tidak tersedia, tampilkan tiga pilihan yang sama di chat dan tunggu jawaban eksplisit. Persetujuan berlaku untuk draft dan tujuan push yang dipilih. Jika isi draft berubah setelah persetujuan, minta persetujuan ulang. Jika `main` maju, sinkronkan perubahan secara aman dan ulangi validasi. Minta persetujuan ulang jika sinkronisasi mengubah isi yang disetujui.

## Push, rilis, dan pemulihan

1. Commit lalu push ke tujuan yang disetujui. Untuk pilihan PR, sertakan ringkasan dan bukti validasi. Repo ini publik, termasuk branch kerja. Simpan hanya materi yang telah disetujui untuk publikasi.
2. Setelah pemilik merge PR, pantau workflow rilis. Jika pemicu otomatis gagal, periksa sebabnya lalu jalankan workflow rilis manual untuk SHA konten yang telah disetujui. Jangan mengganti SHA tanpa validasi dan persetujuan ulang. Jika agent push langsung ke `main`, orchestrator harus meminta agent lain memvalidasi produksi secara independen menggunakan SHA yang dipush serta daftar halaman dan aset terdampak.
3. Pastikan workflow menyelesaikan build, pemeriksaan deployment sementara, promosi, dan verifikasi produksi. Validator produksi harus memastikan SHA konten yang disajikan dan memeriksa nilai, tautan, serta aset terdampak. Jika perubahan menghapus konten, periksa juga URL lamanya. Catat SHA, hasil rilis, dan URL yang diperiksa.
4. Jika rilis gagal atau hasil produksi menyimpang, laporkan gejala dan buktinya. Usulkan perbaikan atau pemulihan deployment untuk persetujuan pemilik. Pemulihan cepat memakai deployment Vercel sebelumnya yang sudah diverifikasi beserta aset hash dalam deployment itu. Untuk pemulihan permanen, siapkan dan rilis commit konten koreksi setelah divalidasi. Jangan mengandalkan build ulang dari sumber lama yang formatnya sudah tidak didukung.
