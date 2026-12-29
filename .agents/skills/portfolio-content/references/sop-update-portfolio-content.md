---
type: sop
status: active
date: 2026-12-28
---

# SOP update portfolio-content

Gunakan SOP ini bersama panduan per jenis data: [[5. sop-update-profil]], [[6. sop-update-pengalaman]], [[7. sop-update-teknologi]], [[8. sop-update-kontak]], [[9. sop-update-project]], [[10. sop-update-blog]], dan [[11. sop-update-aset]].

Aturan status, identitas, dan pemisahan output publik mengikuti [kontrak sumber dua bahasa](../../../../docs/bilingual-source-contract.md).

## Siapkan draft lokal

1. Gunakan repo publik `ifanferdi/portfolio-content`. Catat SHA `origin/main` yang menjadi dasar dan periksa struktur terbaru folder `content/`. Simpan draft dan aset yang belum disetujui di workspace lokal.
2. Pertahankan urutan Project dan Blog di arsip. Letakkan entri baru di awal urutan masing-masing. Untuk Blog, `blog.articleSlugs` menetapkan urutan arsip. Tambahkan slug baru di awal daftar. Jangan mengubah urutan konten lama saat menyuntingnya. Jangan menambahkan field angka `order`.
3. Homepage otomatis memilih lima Project dan tiga artikel Blog terbit terbaru dari `publishedAt`. Tanggal diurutkan menurun, lalu slug menaik untuk tanggal yang sama. Tidak ada daftar kurasi homepage yang perlu disunting.
4. Siapkan teks Indonesia dan Inggris untuk setiap field yang berubah, lalu gabungkan keduanya dalam satu draft. Jangan menanyakan bahasa untuk tiap perubahan. Kalau pemilik hanya mengirim satu bahasa, terjemahkan ke bahasa lain dan sebutkan di draft bahwa versi itu hasil terjemahan. Kedua versi disiapkan dan direview bersama, tetapi tidak harus dirilis bersamaan.
5. Tulis kedua versi dengan gaya kasual dan luwes sesuai bahasanya: bahasa Inggris memakai bahasa sehari-hari yang santai, bahasa Indonesia tidak kaku dan tidak baku berlebihan. Hindari terjemahan harfiah, kalimat yang terlalu panjang, dan istilah teknis yang dipaksakan.
6. Simpan draft dua bahasa, overlay sementara, dan marker review di `drafts/<tiket>/`, atau di salinan kerja lokal `content/` yang belum di-commit. Apa pun lokasinya, draft yang belum disetujui tidak boleh di-commit atau dipush.
7. Dalam draft untuk pemilik, tampilkan entri atau field yang terdampak saja, dengan nilai lama dan baru serta teks Indonesia dan Inggris berdampingan. Untuk penghapusan, tunjukkan bagian yang akan dihapus dan lokasi penggantinya jika ada. Sertakan aset, sumber fakta, tautan, relasi, dan URL publik terdampak. Tandai input yang masih perlu dikonfirmasi. Gunakan seluruh sumber konten untuk validasi, lalu bagikan cuplikan yang diperlukan untuk meninjau perubahan.
8. Jalankan validator dari versi aplikasi pada `main`, yang digunakan workflow rilis. Catat SHA konten, SHA aplikasi, hasil validasi, dan manifest. Hentikan publikasi jika validasi gagal atau input wajib belum lengkap.

Contoh validasi lokal dari `apps/client`. Arahkan `CONTENT_SOURCE` ke folder `content/` pada checkout repo konten dan `CONTENT_SHA` ke SHA penuh revisi yang diuji. Untuk mencatat hasil terhadap SHA tertentu, jalankan dari checkout yang bersih pada SHA tersebut.

```sh
PORTFOLIO_PAGES_BASE_URL=/portfolio-media/ bun run content:prepare --source "$CONTENT_SOURCE" --revision "$CONTENT_SHA" --out "$(mktemp -d)"
```

Perintah ini membaca file dari checkout repo konten pada SHA yang diuji. Periksa JSON, frontmatter, slug, relasi, dan format serta keberadaan aset. Untuk mengulang batas tanggal publikasi yang tercatat di manifest, tambahkan `--published-through "$PUBLISHED_THROUGH"`. Gunakan nilai `publishedThrough` dari manifest rilis yang diuji. Perubahan artikel bertanggal mendatang memerlukan rilis setelah tanggalnya, karena jadwal publikasi otomatis tidak tersedia. Untuk rincian pipeline dan rilis, lihat [[apps/client/docs/9. portfolio-github-pages-vercel|Sumber konten Git dan rilis portofolio]].

Project disimpan lengkap di entri `projects` dalam `content.json`, termasuk ringkasan, overview, role, contributions, teknologi, tautan, tanggal publikasi, dan galeri. Artikel disimpan di `articles/<slug>.md`. Frontmatter JSON berisi `slug`, `title`, `summary`, `categorySlug`, `publishedAt`, dan `projectSlugs`. Body berisi isi dan referensi gambar.

## Batas dua bahasa

Konten dasar tetap satu versi. Konten dasar menyimpan teks Inggris dan data yang tidak diterjemahkan: `profile.name`, socials, email, nomor WhatsApp, organisasi, tanggal, `technologyIds`, URL, relasi `projectSlugs`, `categorySlug`, urutan `blog.articleSlugs`, nama aset, dan urutan galeri.

Field yang diterjemahkan per jenis data:

- Profil: `hook`, `about`, `portrait`, dan `resume`. Nama peran di `roles` tetap memakai teks Inggris dari base di kedua bahasa dan jangan diterjemahkan. Section `portrait` memuat `alt` dan caption per bahasa. Section `resume` menyebut `key`, `mediaType`, dan bahasa dokumen CV; kalau CV belum punya versi Indonesia, tulis `language: "en"` dan minta konfirmasi pemilik.
- Kontak: `heading`, `description`, dan `whatsappMessage`, dengan `whatsappMessage` hanya saat base punya objek WhatsApp. Nomor dan email tetap milik base.
- Pengalaman: `contributions`. Nama peran di `role` tetap memakai teks Inggris dari base di kedua bahasa dan jangan diterjemahkan. Organisasi, periode, dan `technologyIds` tetap di base.
- Skill: `name` dan `description`. Skill dan technology group memakai identitas yang diturunkan dari nama Inggris di base; jangan mengganti nama Inggris itu setelah overlay memakainya, karena identitasnya ikut berubah dan validasi gagal.
- Technology group: `name` saja.
- Project: `title`, `typeLabel`, `summary`, `overview`, `contributions`, dan `media`. Nama peran di `role` tetap memakai teks Inggris dari base di kedua bahasa dan jangan diterjemahkan. Slug, `publishedAt`, tautan, `technologyIds`, dan urutan galeri tetap di base.
- Kategori: `name`; slug tetap di base.
- Artikel: `title`, `summary`, `media`, dan body Markdown. Body dasar ada di `content/articles/<slug>.md`, body Indonesia di `content/localizations/articles/<slug>/id.md` tanpa frontmatter. Frontmatter, `categorySlug`, dan `projectSlugs` tetap satu versi di base.

Kalau `roles` pada profil atau `role` pada pengalaman dan project diisi di `content/localizations.json`, salin teks Inggris dari base apa adanya.

Aturan status:

- Setiap locale punya status dan waktu rilis sendiri. Teks Indonesia berstatus `ready` boleh dirilis saat versi Inggris masih `draft` atau `withdrawn`; base English tetap tayang saat versi Indonesia belum siap. Jangan menahan versi yang sudah disetujui hanya karena versi bahasa lain masih direview.
- `content/localizations.json` lokal boleh memuat entri `draft` selama belum di-commit. File untracked yang sekarang ada adalah draft review dan tidak perlu dihapus. Saat file itu di-commit atau dipush, isinya hanya entri yang disetujui: `ready`, dan `withdrawn` yang memang diputuskan.
- File overlay dan body Indonesia baru di-commit atau dipush setelah client dua bahasa mendukung kontrak dan pemilik menyetujui publikasinya. Di lokal, file itu boleh dipakai untuk review. Tanpa client yang membaca overlay, file yang dipush belum mengubah tampilan publik.
- Jangan menambahkan entri `en` berstatus `draft` atau `withdrawn` hanya untuk menandai terjemahan Inggris yang belum selesai. Base tanpa entri `en` sudah menampilkan teks Inggris secara implisit, dan entri `en` dengan status itu menyembunyikan teks publik tersebut pada client yang mendukung overlay. Menarik versi Inggris adalah keputusan terpisah dengan persetujuan sendiri.
- `migration` tetap `"legacy"` pada pembaruan rutin. Mode `id-required` adalah keputusan migrasi tersendiri, bukan bagian dari perubahan konten.

## Periksa konsistensi dua bahasa

- Penulis konten menentukan kapan sebuah perubahan perlu review lintas bahasa. Untuk perubahan yang tidak menyentuh fakta, angka, tanggal, nama, tautan, atau relasi, review itu boleh dilewati.
- Kalau review dilakukan, bandingkan kedua versi field per field. Fakta, angka, tanggal, nama, tautan, dan klaim harus sama; versi Indonesia tidak boleh menambah atau menghilangkan klaim.
- Baca versi Indonesia sebagai tulisan asli. Kalau terasa seperti terjemahan kata per kata, tulis ulang kalimatnya. Istilah teknis yang lazim dalam bahasa Inggris boleh tetap, dan jenis aplikasi diterjemahkan ke bentuk yang wajar. Nama peran di `roles` (profil) serta `role` (pengalaman dan project) tetap memakai teks Inggris dari base di kedua bahasa dan jangan diterjemahkan.
- Placeholder seperti `{experience}` tetap utuh di kedua versi, dan jumlah paragraf `about` serta `description` tetap sepadan.
- Alt text ditulis per bahasa dan menjelaskan isi gambar yang sebenarnya. Jangan menyalin alt versi Inggris atau menambahkan awalan "gambar" berulang. Caption kosong di base tetap kosong kecuali pemilik menyetujui teksnya; caption `null` tetap `null`.
- Cocokkan alt dan caption setiap media milik locale dengan gambar aslinya, termasuk media yang memakai aset override.
- Kalau satu versi berubah setelah persetujuan, minta persetujuan ulang untuk versi itu. Versi lain yang sudah disetujui dan tidak berubah tetap berlaku.

## Marker review

Penulis konten menentukan kapan perlu review lintas bahasa dan penanda mana yang dipakai. Ikuti keputusan penulis; jangan menambah atau menghapus penanda tanpa arahan.

Marker review tidak memblokir validasi, status locale, atau rilis. Marker hanya catatan untuk penulis dan pemilik, dan tidak mengubah kelengkapan maupun kelayakan rilis.

Marker review hanya hidup di draft lokal, misalnya `drafts/<tiket>/review/flags.json`, dan tidak masuk `content/`, frontmatter, overlay, body artikel, atau artifak rilis. Jangan force-add atau commit draft dan marker review; repository, branch publik, dan riwayat rilis bisa dibaca siapa pun.

## Minta persetujuan

Setelah mengirim draft, tampilkan kotak konfirmasi dengan judul **Publikasikan draft ini?** dan pilihan berikut.

- **Push ke branch main** — publikasikan revisi ini ke repo publik dan picu rilis otomatis.
- **Push ke branch kerja dan buka PR** — publikasikan revisi ini di branch kerja. Pemilik melakukan merge.
- **Minta revisi** — pemilik mengisi catatan lewat kolom teks bebas. Kirim draft baru dan tampilkan kembali kotak konfirmasi.

Jika kotak konfirmasi tidak tersedia, tampilkan tiga pilihan yang sama di chat dan tunggu jawaban eksplisit. Persetujuan berlaku untuk draft dan tujuan push yang dipilih. Sebutkan bahasa yang ikut dirilis dan bahasa yang tetap `draft` atau `withdrawn`; keduanya tidak harus sama. Jika isi draft berubah setelah persetujuan, minta persetujuan ulang. Jika `main` maju, sinkronkan perubahan secara aman dan ulangi validasi. Minta persetujuan ulang jika sinkronisasi mengubah isi yang disetujui.

## Push, rilis, dan pemulihan

1. Commit lalu push ke tujuan yang disetujui. Commit memuat konten yang disetujui untuk locale yang dirilis: teks Inggris di base, entri `id` berstatus `ready`, dan body Indonesia yang disetujui, sesuai cakupan persetujuan. Periksa diff sebelum push: tidak ada draft, marker review, file `drafts/`, atau teks yang belum disetujui. Untuk pilihan PR, sertakan ringkasan dan bukti validasi. Repo ini publik, termasuk branch kerja. Simpan hanya materi yang telah disetujui untuk publikasi.
2. Setelah pemilik merge PR, pantau workflow rilis. Jika pemicu otomatis gagal, periksa sebabnya lalu jalankan workflow rilis manual untuk SHA konten yang telah disetujui. Jangan mengganti SHA tanpa validasi dan persetujuan ulang. Jika agent push langsung ke `main`, orchestrator harus meminta agent lain memvalidasi produksi secara independen menggunakan SHA yang dipush, daftar halaman dan aset terdampak, serta bahasa yang dirilis dan yang masih `draft` atau `withdrawn`.
3. Pastikan workflow menyelesaikan build, pemeriksaan deployment sementara, promosi, dan verifikasi produksi. Validator produksi harus memastikan SHA konten yang disajikan dan memeriksa nilai, tautan, serta aset terdampak pada locale yang dirilis, termasuk alt text per bahasa dan tidak adanya teks draft. Jika perubahan menghapus konten, periksa juga URL lamanya. Catat SHA, hasil rilis, dan URL yang diperiksa. Kalau client belum mendukung overlay, jangan menganggap teks Indonesia sudah tayang dan jangan menyatakan rilis dua bahasa selesai.
4. Jika rilis gagal atau hasil produksi menyimpang, laporkan gejala dan buktinya. Usulkan perbaikan atau pemulihan deployment untuk persetujuan pemilik. Pemulihan cepat memakai deployment Vercel sebelumnya yang sudah diverifikasi beserta aset hash dalam deployment itu. Untuk pemulihan permanen, siapkan dan rilis commit konten koreksi setelah divalidasi. Jangan mengandalkan build ulang dari sumber lama yang formatnya sudah tidak didukung.
