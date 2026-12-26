---
title: Catatan uji obsidian-theme-eye
tags:
	- uji/theme
	- geofisika
aliases:
	- Uji baca
status: draf
tanggal: 2026-12-26
selesai: false
rating: 4
sumber: "[[test-note]]"
---

# Membaca bawah permukaan dari permukaan

Geofisika bekerja dengan cara yang agak tidak langsung. Kita jarang bisa melihat batuan yang ingin kita pahami, jadi yang diukur adalah jejak fisisnya: waktu tempuh gelombang, percepatan gravitasi, resistivitas, atau suhu di dalam sumur. Dari jejak itu disusun model, dan **model selalu lebih sederhana daripada bumi yang diwakilinya**. Istilah yang dipakai untuk langkah ini adalah *inversion*, yaitu mencari parameter bawah permukaan yang responsnya paling mendekati data. Masalahnya, beberapa model yang berbeda bisa menghasilkan respons yang hampir sama. Sifat ini disebut *non-uniqueness*, dan ia tidak hilang hanya karena misfit sudah kecil. Karena itu, informasi geologi, data sumur, dan metode geofisika lain tetap diperlukan untuk mempersempit pilihan.

Pada survei seismik refraksi, sumber getar ditempatkan di satu titik dan *geophone* dipasang berderet di sepanjang lintasan. Gelombang yang tiba paling awal di dekat sumber biasanya merambat langsung di lapisan atas. Semakin jauh jaraknya, gelombang yang sempat menyusuri lapisan lebih cepat di bawah akan menyusul dan tiba lebih dulu. Titik peralihan itu disebut *crossover distance*, dan dari posisinya ketebalan lapisan pertama bisa dihitung. Cara ini **hanya berlaku jika kecepatan bertambah terhadap kedalaman**. Kalau ada lapisan lambat yang terjepit di antara dua lapisan cepat, lapisan itu tidak menghasilkan *head wave* dan luput dari kurva waktu tempuh. Kedalaman lapisan di bawahnya pun ikut keliru, padahal grafiknya terlihat rapi.

## Koreksi data gravitasi

Data gravitasi yang baru dibaca dari alat belum bisa langsung ditafsirkan. Nilainya masih bercampur dengan pengaruh pasang surut, *drift* alat, lintang, ketinggian, dan topografi di sekitar titik ukur. Koreksi dilakukan satu per satu, dan urutannya perlu dicatat supaya orang lain bisa mengulang perhitungan yang sama. Gradien *free-air* yang lazim dipakai adalah 0,3086 mGal per meter, sehingga **kesalahan elevasi sepuluh sentimeter saja sudah setara dengan sekitar 0,03 mGal**. Untuk survei regional angka itu mungkin tidak terasa. Untuk *microgravity*, yang mencari rongga atau perubahan massa fluida di reservoir, angka yang sama bisa menutupi sinyal yang dicari. Itulah sebabnya pengukuran posisi dalam survei seperti ini diperlakukan seserius pembacaan gravitasinya.

### Anomali Bouguer

Setelah koreksi *free-air*, massa batuan di antara titik ukur dan bidang acuan ikut diperhitungkan lewat koreksi Bouguer. Bentuk paling sederhananya menganggap massa itu sebagai lempeng datar tak hingga dengan densitas seragam. Anggapan ini kasar, terutama di daerah gunung api yang lerengnya curam, sehingga *terrain correction* ditambahkan untuk memperbaikinya. Pilihan densitas juga berpengaruh besar. Nilai 2,67 g/cm³ sering dipakai sebagai acuan kerak benua, tetapi **batuan vulkanik muda yang berpori bisa jauh lebih ringan** daripada itu. Jika densitasnya tidak cocok, peta anomali akan meniru bentuk topografi. Gejala tersebut mudah dikenali: bukit tampak sebagai anomali, padahal yang terlihat hanyalah koreksi yang berlebihan atau kurang.

#### Persamaan yang dipakai

Koreksi lempeng Bouguer ditulis $\Delta g_B = 2\pi G \rho h$, dengan $G$ konstanta gravitasi, $\rho$ densitas, dan $h$ ketinggian. Anomali Bouguer lengkapnya:

$$
\Delta g = g_{obs} - g_{\phi} + 0{,}3086\,h - 0{,}04193\,\rho h + T
$$

Di sini $h$ dalam meter, $\rho$ dalam g/cm³, dan $T$ adalah koreksi medan dalam mGal.

##### Persamaan panjang untuk uji scroll

$$
\mathrm{RMS} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}\left(\frac{d_i^{obs}-d_i^{cal}}{\sigma_i}\right)^2}, \qquad \Phi(\mathbf{m}) = \left\|\mathbf{W}_d\left(\mathbf{d}^{obs}-F(\mathbf{m})\right)\right\|^2 + \lambda\left\|\mathbf{W}_m\left(\mathbf{m}-\mathbf{m}_{ref}\right)\right\|^2
$$

###### Heading tingkat enam

Paragraf pendek di bawah H6, untuk memeriksa apakah heading kecil tetap terbaca sebagai heading.

## Panas bumi dan aliran kalor

Di lapangan panas bumi, data suhu dari sumur sering menjadi pegangan pertama. Kalau suhu naik kira-kira linier terhadap kedalaman, perpindahan panasnya didominasi konduksi dan hukum Fourier bisa dipakai langsung. Kalau suhu hampir tetap sepanjang ratusan meter, kemungkinan besar fluida sedang bergerak naik turun dan mencampur panas secara *convective*. **Perbedaan bentuk kurva itu lebih informatif daripada satu angka suhu maksimum.** Di atas zona konveksi biasanya ada lapisan penudung, atau *clay cap*, yang kaya mineral lempung hasil *hydrothermal alteration*. Lapisan ini cenderung konduktif secara listrik, sehingga metode *magnetotelluric* sering dipakai untuk memetakan sebaran dan ketebalannya. Meski begitu, resistivitas rendah tidak otomatis berarti sistemnya masih panas, karena mineral lempung tetap tinggal setelah sistemnya mendingin.

Kedalaman yang bisa dijangkau metode *magnetotelluric* bergantung pada frekuensi dan resistivitas medium. Ukurannya disebut *skin depth*, kira-kira $\delta \approx 503\sqrt{\rho/f}$ meter, dengan $\rho$ dalam ohm meter dan $f$ dalam hertz. Untuk medium 100 ohm meter pada frekuensi 1 Hz, hasilnya sekitar lima kilometer. **Frekuensi rendah menembus lebih dalam, tetapi resolusinya lebih kasar** dan waktu perekamannya lebih lama. Di dekat permukiman, jaringan listrik dan pompa menambah *noise* yang kadang lebih kuat daripada sinyal alami. Pengukuran malam hari dan *remote reference* membantu, walaupun tidak selalu cukup. Pada akhirnya, orang yang menafsirkan data perlu tahu bagian mana dari kurva yang memang berasal dari bumi dan bagian mana yang berasal dari kabel di pinggir jalan.

## Gaya teks

Kalimat ini memuat **teks bold**, *teks italic*, ***teks bold italic***, ~~teks dicoret~~, ==teks highlight==, ==highlight dengan **bold** dan *italic*==, `inline code`, dan <kbd>Cmd</kbd> + <kbd>P</kbd>.

Tautan: [[test-note]], [[test-note#Koreksi data gravitasi|internal dengan alias]], [tautan eksternal](https://docs.obsidian.md), [[Catatan yang belum ada]], dan [eksternal dengan **bold** dan *italic*](https://docs.obsidian.md).

Tag: #geofisika #uji/theme. Footnote pendek[^1] dan footnote panjang[^2].

### Heading dengan **bold**, *italic*, dan `code`

Paragraf pembanding setelah heading campuran.

## Daftar

- Akuisisi data
	- Seismik refraksi
		- Jarak antar-*geophone* 5 m
		- **Sumber getar** palu 8 kg
	- Gravitasi
- Pengolahan data yang kalimatnya sengaja dibuat panjang supaya terlihat apakah baris kedua sejajar dengan baris pertama, termasuk di layar iPad yang sempit
- Interpretasi

1. Periksa kalibrasi alat
2. Ukur di titik *base*
	1. Catat waktu
	2. Catat tinggi alat
3. Ulangi di akhir hari

- [ ] Hitung koreksi pasang surut
- [x] Unduh data elevasi
	- [ ] Periksa datum
- [ ] Gambar peta anomali

## Kutipan dan callout

> Semua model salah, tetapi sebagian berguna. Kutipan ini memuat **bold**, *italic*, dan [[test-note|tautan]].
>
> > Kutipan bertingkat di dalam kutipan.

> [!note] Catatan dengan **bold** dan *italic*
> Isi callout dengan **bold**, *italic*, `inline code`, dan [[test-note|tautan]].

> [!abstract] Ringkasan
> Isi callout abstract.

> [!info] Informasi
> Isi callout info.

> [!todo] Yang harus dikerjakan
> - [ ] Tugas di dalam callout

> [!tip]- Foldable, tertutup
> Isi ini hanya muncul setelah dibuka.

> [!success]+ Foldable, terbuka
> Isi callout success.

> [!question] Pertanyaan
> Isi callout question.

> [!warning] Peringatan
> Isi callout warning.
>
> > [!danger] Callout bertingkat
> > Isi callout danger di dalam warning.

> [!failure] Gagal
> Isi callout failure.

> [!bug] Bug
> Isi callout bug.

> [!example] Contoh
> $v_s = \sqrt{\mu/\rho}$

> [!quote] Kutipan
> Isi callout quote.

## Tabel

| Metode | Sifat fisis | Satuan |
|---|---|---:|
| Gravitasi | **Densitas** | g/cm³ |
| Magnetik | *Susceptibility* | SI |
| Seismik | Kecepatan gelombang | m/s |

Tabel lebar:

| Titik | Easting | Northing | Elevasi | g terbaca | Koreksi pasang surut | Koreksi drift | Koreksi lintang | Free-air | Bouguer | Terrain | Anomali lengkap |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ST-01 | 431200 | 9141300 | 1250,42 | 1980,113 | 0,021 | -0,004 | 12,318 | 385,880 | -139,991 | 2,114 | 31,442 |
| ST-02 | 431450 | 9141320 | 1262,07 | 1977,802 | 0,024 | -0,006 | 12,317 | 389,475 | -141,295 | 2,380 | 31,058 |

*Angka di tabel ini contoh untuk uji tampilan, bukan data lapangan.*

## Kode

```python
import numpy as np

# Skin depth magnetotelluric dalam meter
def skin_depth(rho: float, freq: float) -> float:
    """rho dalam ohm meter, freq dalam hertz."""
    if freq <= 0:
        raise ValueError("frekuensi harus positif")
    return 503.0 * np.sqrt(rho / freq)

hasil = {f: round(skin_depth(100.0, f), 1) for f in (0.01, 0.1, 1.0, 10.0, 100.0, 1000.0) if skin_depth(100.0, f) > 10.0}
print(hasil)
```

```fish
for f in *.csv
    echo "memproses $f"
end
```

## Embed, gambar, dan Mermaid

![[test-note#Tabel]]

![Dua lapisan sederhana|320](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzMjAgMTYwIj48cmVjdCB3aWR0aD0iMzIwIiBoZWlnaHQ9IjcwIiBmaWxsPSIjYzJhNjhhIi8+PHJlY3QgeT0iNzAiIHdpZHRoPSIzMjAiIGhlaWdodD0iOTAiIGZpbGw9IiM3NTU2M2EiLz48L3N2Zz4=)

```mermaid
flowchart LR
    A[Akuisisi] --> B[Koreksi]
    B --> C{Misfit kecil?}
    C -- ya --> D[Interpretasi]
    C -- tidak --> E[Perbarui model]
    E --> B
```

---

[^1]: Footnote satu kalimat.
[^2]: Footnote yang lebih panjang, dengan **bold**, *italic*, dan `code`, supaya terlihat apakah ukuran teks kecil masih nyaman dibaca.
