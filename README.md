# Kalkulator Sederhana

## Pendahuluan

Kalkulator Sederhana adalah program berbasis Python untuk melakukan perhitungan matematika dasar dengan mudah dan cepat. Program ini dikembangkan secara kolaboratif menggunakan Git dan GitHub untuk mata kuliah CSP1071 Pengenalan Pemrograman, Universitas Sam Ratulangi.

## Fitur Utama

- Penjumlahan (+)
- Pengurangan (-)
- Perkalian (*)
- Pembagian (/)

## Prasyarat

- Python 3
- Visual Studio Code dengan ekstensi Python dan Python Debugger

## Panduan Instalasi

1. Buka [repositori proyek](https://github.com/jeposh12/Proyek-Kolaborasi-Python---).
2. Klik **Code**, lalu pilih **Download ZIP**.
3. Ekstrak file ZIP.

Alternatif dengan Git:

```bash
git clone https://github.com/jeposh12/Proyek-Kolaborasi-Python---.git
cd Proyek-Kolaborasi-Python---
```

## Panduan Menjalankan

1. Buka file Membuat Kerangka Kalkulator dengan Visual Studio Code.
2. Jalankan file menggunakan *Python Debugger*.

## Contoh Penggunaan

```text
=== KALKULATOR SEDERHANA ===
Masukkan angka pertama: 100
Masukkan operator (+): *
Masukkan angka kedua: 100
Hasil: 10000.0
```

## Struktur Proyek

| Berkas | Peran |
|---|---|
| `Membuat Kerangka Kalkulator` | Program kalkulator |
| `README.md` | Dokumentasi proyek |

## Dokumentasi Teknis

### Flowchart

```mermaid
flowchart TD
    A([Mulai]) --> B[/Masukkan angka pertama/]
    B --> C[/Masukkan operator/]
    C --> D[/Masukkan angka kedua/]
    D --> E[Hitung sesuai operator]
    E --> F[/Tampilkan hasil/]
    F --> G([Selesai])
```
### Penjelasan Alur

1. Program menampilkan judul kalkulator.
2. Pengguna memasukkan angka pertama, operator, lalu angka kedua.
3. Program menghitung kedua angka sesuai operator.
4. Program menampilkan hasil, lalu selesai.

## Penalaran Solusi

1. *Masalah.* Masukan: dua angka dan satu operator. Keluaran: hasil perhitungan.
2. *Ide utama.* Operator yang dipilih menentukan operasi hitung yang dijalankan.
3. *Langkah.* Lihat flowchart dan penjelasan alur di atas.
4. *Alasan.* Satu alur masukan dipakai untuk keempat operasi, sehingga pengguna mudah memakainya.
5. *Bukti dan batasan.*

| Masukan | Keluaran diharapkan | Keluaran nyata |
|---|---|---|
| 100 * 100 | 10000.0 | 10000.0 |
| 10 + 5 | 15.0 | Belum diuji |
| 10 - 5 | 5.0 | Belum diuji |
| 10 / 5 | 2.0 | Belum diuji |

Batasan: program menghitung dua angka dalam satu kali jalan. Pembagian dengan nol dan masukan tidak valid belum diuji.

## Daftar Kontributor

| No | Nama Lengkap | NIM | Akun GitHub | Peran |
|---|---|---|---|---|
| 1 | Jeremia Posumah | 260211060111 | [jeposh12](https://github.com/jeposh12) | Project Maintainer |
| 2 | Avril Mogonta | 260211060010 | [breadkitties](https://github.com/breadkitties) | Contributor |
| 3 | Monicha Samodara | 260211060062 | [monichasamodara026-beep](https://github.com/monichasamodara026-beep) | Contributor |
| 4 | Sheryl Walewangko | 260211060142 | [levinasheryl](https://github.com/levinasheryl) | Contributor |
