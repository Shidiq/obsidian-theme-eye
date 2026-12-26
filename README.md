# obsidian-theme-eye

Theme Obsidian untuk membaca paragraf panjang, dalam mode gelap dan terang. Hanya CSS, tanpa font atau aset dari internet.

Diuji di Obsidian 1.16.2 untuk macOS. Tampilan iPad baru diuji lewat emulasi mobile di Mac.

| Gelap | Terang |
|---|---|
| ![Paragraf panjang dalam mode gelap](screenshots/reading-dark.png) | ![Paragraf panjang dalam mode terang](screenshots/reading-light.png) |

| Callout | iPad (emulasi) |
|---|---|
| ![Kutipan dan callout dalam mode gelap](screenshots/callouts-dark.png) | ![Tampilan iPad portrait dalam mode gelap](screenshots/ipad-dark.png) |

## Pasang lewat BRAT

Berlaku untuk macOS dan iPad.

1. Pasang plugin komunitas **BRAT** dan aktifkan.
2. Buka Settings > BRAT, lalu di bagian Beta themes pilih **Add beta theme**.
3. Masukkan `Shidiq/obsidian-theme-eye`, tanpa akhiran `.git`. BRAT memasang theme dan langsung mengaktifkannya.
4. Setel Settings > Appearance > Font size ke **18** di setiap perangkat. Obsidian menyimpan ukuran ini per perangkat dan theme tidak menimpanya.

Jika muncul pesan "There is no theme.css or theme-beta.css file", periksa alamatnya. Alamat clone yang berakhiran `.git` selalu gagal di BRAT. Pesan yang sama juga muncul jika `raw.githubusercontent.com` tidak bisa diakses dari jaringanmu.

BRAT mengambil `theme.css` dan `manifest.json` dari branch `main`, jadi pembaruan mengikuti isi branch itu, bukan halaman Releases.

## Pasang manual di macOS

Unduh `theme.css` dan `manifest.json` dari [release terbaru](https://github.com/Shidiq/obsidian-theme-eye/releases/latest). Jalankan perintah ini di fish, dari folder tempat kedua file itu berada. Ganti path vault dengan milikmu.

```fish
set vault "$HOME/path/ke/vault"
mkdir -p "$vault/.obsidian/themes/obsidian-theme-eye"
cp manifest.json theme.css "$vault/.obsidian/themes/obsidian-theme-eye/"
```

Lalu di Obsidian:

1. Buka Settings > Appearance > Themes dan pilih `obsidian-theme-eye`.
2. Setel Settings > Appearance > Font size ke **18**.

Untuk memperbarui, jalankan lagi perintah `cp`.

## Pasang manual di iPad

Pakai vault yang tersinkron lewat iCloud. Pasang theme dari Mac seperti di atas, lalu:

1. Tunggu iCloud selesai menyinkronkan, kemudian buka vault di iPad.
2. Jika muncul pertanyaan "Do you trust the author of this vault?", theme baru aktif setelah pertanyaan itu dijawab.
3. Pilih theme di Settings > Appearance jika belum aktif, dan setel Font size ke 18.

Folder `.obsidian` tersembunyi di aplikasi Files, jadi menyalin langsung di iPad lebih merepotkan.

## Pengaturan

Pengaturan muncul jika plugin komunitas **Style Settings** terpasang. Tanpa plugin itu, theme memakai nilai bawaan. Nilai yang sama bisa diubah di bagian 2 `theme.css`.

| Pengaturan | Pilihan | Bawaan |
|---|---|---|
| Kecerahan teks isi (gelap) | redup 8:1, normal 9:1, terang 10:1 | normal |
| Kecerahan latar (gelap) | lebih gelap, normal, lebih terang | normal |
| Font smoothing mode gelap | antialiased, auto | antialiased |
| Font smoothing mode terang | auto, antialiased | auto |
| Font isi | sans (Avenir Next), serif (Charter) | sans |
| Weight | 400-500 | 400 |
| Line-height | 1.4-2.0 | 1.7 |
| Letter-spacing | 0-0.03em | 0.005em |
| Lebar baris | 28-42 kali ukuran teks | 34.5 |
| Bold ikut warna teks isi | ya, tidak | tidak |
| Italic ikut warna teks isi | ya, tidak | tidak |

- Avenir Next hanya punya weight 400 dan 500, jadi nilai di antaranya tampil sebagai 500. Charter tidak punya 500, jadi semua nilai tampil sebagai 400.
- Font smoothing hanya berpengaruh di macOS.
- Font yang dipilih di Settings > Appearance selalu didahulukan.
- Teks redup di latar lebih terang turun ke 7,3:1. Teks terang di latar lebih gelap naik ke 10,7:1.

## Mencari penyebab teks berbayang

Ubah satu pengaturan, baca paragraf yang sama beberapa menit, lalu kembalikan sebelum mencoba yang lain. Urutan yang disarankan:

1. Font smoothing mode gelap: `antialiased` lawan `auto`
2. Kecerahan teks isi
3. Kecerahan latar
4. Weight 400 lawan 500
5. Font sans lawan serif

`test-note.md` berisi paragraf panjang dan semua elemen untuk pembanding.

## Batasan

- Di Live Preview, baris kode panjang dilipat, bukan di-scroll. Jarak paragrafnya lebih longgar karena baris kosong tetap dihitung, dan warna sintaks sedikit berbeda dari Reading view.
- Di PDF, tabel dan rumus yang lebih lebar dari kertas terpotong.
- Kontras plugin komunitas lain tidak diperiksa.

## Lisensi

[MIT](LICENSE)
