# Kuis Jajan SD — katalog bertingkat

## Struktur
- `index.html`: sistem utama, login, profil, poin, progres, materi PDF, dan koneksi Supabase.
- `data/katalog.js`: daftar kelas.
- `data/kelas-x/katalog.js`: daftar mata pelajaran di kelas tersebut.
- `data/kelas-x/nama-mapel/katalog.js`: daftar BAB/level untuk mata pelajaran tersebut.
- `data/kelas-x/nama-mapel/bab-n.js`: soal Easy, Normal, dan Hard untuk satu BAB.

Katalog dibaca berjenjang saat aplikasi mulai. File soal BAB baru dimuat hanya ketika siswa menekan salah satu mode kuis pada BAB itu.

## Cara menambah kelas
1. Buat folder, misalnya `data/kelas-5/`.
2. Buat `data/kelas-5/katalog.js` berisi daftar mata pelajaran (lihat contoh katalog kelas lain).
3. Daftarkan kelas baru di `data/katalog.js`, termasuk `id`, `title`, dan `catalog`.

## Cara menambah mata pelajaran
1. Buat folder mapel, misalnya `data/kelas-5/ipa/`.
2. Buat `data/kelas-5/ipa/katalog.js` berisi identitas kelas, nama mapel, dan daftar BAB (lihat contoh katalog mapel).
3. Daftarkan mapel tersebut pada `data/kelas-5/katalog.js`.

## Cara menambah BAB/level
1. Buat file soal, misalnya `data/kelas-5/ipa/bab-1.js`.
2. Daftarkan `title`, `description`, `dataFile`, `dataId`, dan `counts` di katalog mapel.
3. Pastikan `dataId` sama persis dengan ID yang dipakai file BAB.
4. Pertahankan format `window.QUIZ_BAB_DATA["id-bab"] = { modes: { easy, normal, hard } }`. Salin pola dari file BAB yang sudah ada.

## Contoh format katalog
Lihat file katalog yang sudah tersedia sebagai contoh langsung. Path dan kapitalisasi nama file harus sama persis.

## Catatan penting
- Jangan mengubah `dataId` tanpa memperbarui file BAB pasangannya.
- Jangan menyimpan password, service_role key, atau data rahasia di file JavaScript publik.
- Katalog dan soal di GitHub Pages dapat dibaca pengunjung.
- Data akun, profil, poin, progres, riwayat, dan materi PDF tetap menggunakan mekanisme yang sudah ada.
- Uji di branch/copy terlebih dahulu sebelum mengganti website aktif.
