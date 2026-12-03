# bahasa-lint

Linter ejaan dan gaya bahasa Indonesia untuk dokumentasi Markdown. Memeriksa kata tidak baku, bahasa informal, kata ulang yang ditulis dengan angka, spasi ganda, dan istilah Inggris yang sudah punya padanan Indonesia. Berjalan sepenuhnya di komputer Anda, tanpa koneksi internet, tanpa dependensi.

## Contoh

Isi berkas `contoh.md`:

```markdown
# Panduan

Silahkan download file panduan ini. Anak2 wajib membacanya agar tidak ketinggalan info.

Praktek langsung lebih baik daripada teori saja. Kalau ada kendala, silahkan hubungi admin.
```

Jalankan `bahasa-lint contoh.md`, hasilnya:

```text
contoh.md:3:1  warning Kata tidak baku: "Silahkan", gunakan "silakan"  (kata-tidak-baku)
contoh.md:3:10  info    Ada padanan Indonesia: "download", gunakan "unduh"  (istilah-inggris)
contoh.md:3:19  info    Ada padanan Indonesia: "file", gunakan "berkas"  (istilah-inggris)
contoh.md:3:37  warning Kata ulang tidak ditulis dengan angka 2: "Anak2", tulis "Anak-Anak"  (kata-ulang-angka)
contoh.md:5:1  warning Kata tidak baku: "Praktek", gunakan "praktik"  (kata-tidak-baku)
contoh.md:5:69  warning Kata tidak baku: "silahkan", gunakan "silakan"  (kata-tidak-baku)

1 berkas diperiksa, 6 temuan, 4 peringatan.
```

## Pemasangan

Perlu Node.js 18 atau yang lebih baru.

```bash
npm install -g bahasa-lint
```

Atau tanpa memasang, jalankan langsung:

```bash
npx bahasa-lint README.md
```

## Pemakaian

```text
bahasa-lint [opsi] <berkas-atau-folder...>
```

- Sasaran bisa berupa satu berkas, beberapa berkas, atau folder. Untuk folder, semua berkas berakhiran `.md`, `.mdx`, `.markdown`, dan `.txt` di dalamnya ikut diperiksa.
- `--no-info` menyembunyikan saran tingkat info.
- `--json` menampilkan hasil dalam format JSON.
- Kode keluar 1 bila ditemukan peringatan, dan 0 bila bersih, sehingga mudah dipasang di CI.

## Aturan

| ID | Tingkat | Contoh |
|----|---------|--------|
| kata-tidak-baku | warning | `silahkan` → `silakan` |
| bahasa-informal | warning | `gak` → `tidak` |
| kata-ulang-angka | warning | `anak2` → `anak-anak` |
| spasi-ganda | warning | spasi ganda di tengah kalimat |
| istilah-inggris | info | `download` → `unduh` |

Kamus kata tidak baku dan bahasa informal ada di berkas `data/kata.json`, silakan tambah sendiri bila perlu.

## Konfigurasi

Buat berkas `.bahasalintrc.json` di folder kerja untuk mengatur pemeriksaan:

```json
{ "ignore": ["file"], "disable": ["istilah-inggris"] }
```

- `ignore`: daftar kata yang dikecualikan dari pemeriksaan.
- `disable`: daftar ID aturan yang dimatikan.

## Pengembangan

```bash
npm test
```

## Lisensi

MIT
