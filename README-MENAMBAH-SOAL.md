# Kuis Jajan SD — Struktur Modular

## Struktur folder
- `index.html` — sistem utama: login, profil, poin, progres, riwayat, kuis, dan koneksi Supabase.
- `data/kelas-1.js`, `data/kelas-4.js`, `data/kelas-3.js` — bank soal per kelas.

## Menambah soal
Edit file kelas yang sesuai. Tambahkan soal di dalam `questions` pada mode `easy`, `normal`, atau `hard`.

Format satu soal:
```js
{question:"Pertanyaan",options:{A:"Pilihan A",B:"Pilihan B",C:"Pilihan C",D:"Pilihan D"},answer:"A"}
```

## Menambah BAB / level
Di dalam `levels`, tambahkan objek level baru dengan `title`, `description`, dan `modes`:
```js
{
  title:"Level 3 - BAB 3",
  description:"Judul materi",
  modes:{
    easy:{questions:[ /* soal Easy */ ]},
    normal:{questions:[ /* soal Normal */ ]},
    hard:{questions:[ /* soal Hard */ ]}
  }
}
```

## Menambah mata pelajaran
Tambahkan objek mata pelajaran baru di dalam `window.QUIZ_PACKAGES.push(...)` pada file kelas yang sesuai:
```js
{
  class:"Kelas 2",
  subject:"Matematika",
  levels:[
    {
      title:"Level 1 - BAB 1",
      description:"Bilangan",
      modes:{
        easy:{questions:[]},
        normal:{questions:[]},
        hard:{questions:[]}
      }
    }
  ]
}
```

## Menambah kelas baru
1. Salin salah satu file `data/kelas-*.js`, lalu ganti nama file dan nilai `class`.
2. Isi daftar mata pelajaran dan level kelas baru.
3. Tambahkan tag script di `index.html` sebelum script utama, contoh:
```html
<script src="data/kelas-2.js"></script>
```

Aturan poin, pembukaan mode, bonus, penyimpanan progres, akun, dan Supabase tetap berada di `index.html`. Pemisahan ini hanya memindahkan data soal.
