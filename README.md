# Modul 13 - Variabel Statis dan Variabel Instance

Repositori ini berisi kumpulan contoh program Python untuk mempelajari **variabel statis (static variable)** dan **variabel instance**. Materi disusun sebagai latihan pemrograman dasar lanjutan dan dapat dijalankan langsung oleh pemula.

## Tentang Project

Program pada folder ini membahas:

- Perbedaan variabel statis dan variabel instance
- Cara mengakses variabel statis dan variabel instance
- Penggunaan static variable pada sebuah kelas
- Penggunaan `static method`
- Penggunaan `class method`
- Penghitungan data bersama menggunakan variabel kelas

## Struktur Folder

| Nama File | Materi yang Dipelajari |
|---|---|
| `VariabelStatis.py` | Contoh variabel statis dan variabel instance |
| `VariabelInstance.py` | Cara menambahkan dan mengakses variabel instance |
| `AksesStaticVariable_InstanceVariable.py` | Perbedaan cara mengakses kedua jenis variabel |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Implementasi variabel statis dengan `static method` |
| `Latihan.py` | Contoh program pengelolaan data buku |
| `StudiKasus.py` | Studi kasus pengelolaan data pegawai |
| `Tugas.py` | Tugas pengelolaan karyawan dan gaji perusahaan |

## Persyaratan

Untuk menjalankan project ini, pastikan **Python 3** sudah terpasang.

Periksa versi Python melalui Command Prompt atau Terminal:

```bash
python --version
```

## Cara Menjalankan Program

1. Download atau clone repositori ini:

   ```bash
   git clone https://github.com/ElisSiti27/modul13-pemograman-lanjutan-elis.git
   ```

2. Masuk ke folder project:

   ```bash
   cd modul13-pemograman-lanjutan-elis
   ```

3. Jalankan salah satu file Python. Contohnya:

   ```bash
   python VariabelStatis.py
   ```

4. Untuk contoh yang meminta input, masukkan data sesuai pilihan yang ditampilkan di terminal.

## Konsep Singkat

### Variabel Statis

Variabel statis atau **class variable** dimiliki oleh kelas. Semua objek dari kelas tersebut dapat menggunakan nilai yang sama.

```python
class Mobil:
    jumlah_roda = 4
```

Variabel `jumlah_roda` dapat diakses dengan:

```python
print(Mobil.jumlah_roda)
```

### Variabel Instance

Variabel instance milik setiap objek secara terpisah. Nilainya dapat berbeda pada setiap objek.

```python
class Mobil:
    def __init__(self, merek):
        self.merek = merek

mobil1 = Mobil("Toyota")
mobil2 = Mobil("Honda")
```

`mobil1.merek` adalah `"Toyota"` dan `mobil2.merek` adalah `"Honda"`.

## Hasil yang Diharapkan

Setelah menjalankan program, pengguna dapat:

- Melihat perbedaan data milik kelas dan data milik objek
- Memahami cara menghitung jumlah objek
- Menggunakan variabel dan method bersama antar objek
- Menjalankan program interaktif melalui terminal

## Catatan

- Jalankan file dari terminal atau VS Code agar output dan input dapat terlihat dengan jelas.
- Nama file dan nama kelas dapat diganti, tetapi pastikan pemanggilannya juga diperbarui.
- Gunakan `python nama_file.py` untuk menjalankan sebuah file.

## Lisensi

Project ini dibuat untuk keperluan pembelajaran dan latihan pemrograman Python.
