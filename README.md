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
