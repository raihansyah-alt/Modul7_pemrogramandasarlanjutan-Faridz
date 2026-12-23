# Modul 7 — Inheritance dan Method Overriding

Kumpulan program praktikum Python untuk mempelajari konsep dasar pemrograman berorientasi objek (Object-Oriented Programming/OOP), khususnya **inheritance (pewarisan)**, **method overriding**, dan penggunaan `super()`.

Repositori ini berisi contoh-contoh kecil yang dapat dijalankan satu per satu. Program ditujukan untuk mahasiswa atau pemula yang sedang belajar Python.

## Tujuan Pembelajaran

Setelah mempelajari contoh dalam folder ini, pembaca diharapkan dapat:

- Mengenali class, object, atribut, dan method.
- Memahami hubungan superclass (kelas induk) dan subclass (kelas turunan).
- Menggunakan inheritance untuk memakai kembali kode dari class lain.
- Menambahkan atribut pada subclass dengan `__init__()` dan `super()`.
- Mengganti perilaku method superclass melalui overriding.
- Memahami bahwa Python tidak memilih method dengan nama sama berdasarkan jumlah parameter seperti method overloading di beberapa bahasa lain.
- Melihat penerapan polimorfisme melalui method yang sama pada objek dengan jenis berbeda.

## Konsep Singkat

### Class dan object

**Class** adalah cetak biru yang mendefinisikan data dan perilaku. **Object** adalah contoh nyata yang dibuat dari class. Contohnya, `Dog` adalah class dan `dog = Dog()` membuat sebuah object.

### Atribut dan method

**Atribut** menyimpan data object, misalnya `name`, `age`, atau `price`. **Method** adalah fungsi di dalam class yang mendefinisikan perilaku object, misalnya `speak()` atau `display_info()`.

Parameter `self` merujuk ke object yang sedang menjalankan method. Karena itu, `self.name` berarti atribut `name` milik object tersebut.

### Inheritance

Inheritance memungkinkan subclass mewarisi atribut dan method dari superclass. Sintaks `class Dog(Animal):` berarti `Dog` merupakan subclass dari `Animal`.

- **Single inheritance**: satu subclass mewarisi satu superclass secara langsung.
- **Multilevel inheritance**: pewarisan berlanjut beberapa tingkat, misalnya `Animal` → `Bird` → `Penguin`.

Inheritance bermanfaat untuk memakai kembali kode umum, lalu menambahkan hal khusus pada subclass.

### `__init__()` dan `super()`

`__init__()` adalah method khusus yang dijalankan saat object dibuat. Biasanya method ini digunakan untuk mengisi atribut awal.

`super()` digunakan untuk memanggil implementasi method dari superclass sesuai urutan pencarian method Python. Saat subclass memiliki `__init__()` sendiri, panggil `super().__init__(...)` jika atribut superclass juga perlu diinisialisasi.

### Method overriding

Overriding terjadi ketika subclass mendefinisikan method dengan nama yang sama seperti method superclass. Saat method dipanggil pada object subclass, implementasi subclass yang digunakan. Subclass masih dapat menjalankan implementasi superclass dengan `super().nama_method()`.

### Overloading dan polimorfisme

Python tidak mendukung pemilihan beberapa definisi method dengan nama sama berdasarkan jumlah parameter. Jika sebuah class mendefinisikan nama method yang sama beberapa kali, definisi terakhir menggantikan definisi sebelumnya. Salah satu solusi sederhana adalah menggunakan parameter default.

Polimorfisme terlihat ketika method bernama sama memberi perilaku berbeda bergantung pada object-nya. Contohnya, `get_interest_rate()` mengembalikan bunga tabungan atau deposito sesuai jenis rekening. Perlu dibedakan: Python tetap memiliki fitur lain seperti operator overloading; batasan yang ditunjukkan pada contoh adalah pendefinisian method biasa berulang dengan nama sama.

## Daftar Program

| File | Materi |
| --- | --- |
| `KonsepInheritance.py` | Subclass memakai method superclass tanpa mendefinisikannya ulang. |
| `SingleInheritance.py` | Single inheritance: `Bird` mewarisi `Animal`. |
| `PewarisanBertingkat.py` | Multilevel inheritance: `Penguin` mewarisi kemampuan dari `Bird` dan `Animal`. |
| `LatihanInheritance.py` | `Student` dan `Teacher` mewarisi data dan method dari `Person`; menggunakan `super()`. |
| `SubclassdariSuperclass.py` | `Car` mewarisi `Vehicle`, menambah atribut, dan memperluas `show_info()`. |
| `TugasInheritance.py` | `Book` dan `Laptop` mewarisi data produk dan menambahkan informasi khusus. |
| `TokoOnlineInheritance.py` | Contoh inheritance untuk produk elektronik dan pakaian. |
| `KonsepOverriding.py` | `Dog` mengganti method `sound()` milik `Animal`. |
| `LatihanOverriding.py` | `Student` dan `Teacher` memberi implementasi `greet()` yang berbeda. |
| `OverridingMetode.py` | Overriding dengan `super()` untuk mempertahankan perilaku superclass. |
| `MetodeSuper().py` | `Employee` memperluas `display()` milik `Person`. |
| `OverloadingTidakDidukungPython.py` | Definisi method bernama sama, efek definisi terakhir, dan solusi parameter default. |
| `StudiKasusOverriding.py` | Jenis rekening mengganti method untuk memberikan suku bunga berbeda. |
| `TugasBankAccountOverriding.py` | Menghitung bunga untuk beberapa jenis rekening melalui satu fungsi. |

## Persiapan

- Python 3 terpasang.
- Tidak ada dependensi atau library tambahan; semua contoh menggunakan fitur bawaan Python.

Periksa instalasi Python dari terminal:

```powershell
python --version
```

## Menjalankan Program

Buka PowerShell di folder project, lalu jalankan file yang ingin dipelajari. Contoh:

```powershell
python .\KonsepInheritance.py
python .\KonsepOverriding.py
python .\TugasBankAccountOverriding.py
```

Nama file `MetodeSuper().py` mengandung tanda kurung, jadi gunakan tanda kutip:

```powershell
python ".\MetodeSuper().py"
```

Setiap file adalah contoh mandiri. Pelajari class dan method-nya, jalankan program, lalu ubah nilai atau teks untuk melihat pengaruhnya terhadap output.

## Urutan Belajar yang Disarankan

1. Mulai dari `KonsepInheritance.py` dan `SingleInheritance.py`.
2. Lanjutkan ke `PewarisanBertingkat.py` untuk melihat pewarisan beberapa tingkat.
3. Pelajari `LatihanInheritance.py` dan `SubclassdariSuperclass.py` untuk memahami `__init__()` dan `super()`.
4. Baca `KonsepOverriding.py`, `LatihanOverriding.py`, dan `OverridingMetode.py`.
5. Pelajari `OverloadingTidakDidukungPython.py` untuk melihat perbedaan overloading dan overriding.
6. Akhiri dengan contoh produk dan rekening bank untuk melihat penerapan konsep secara bersama-sama.

## Contoh Hasil

`TugasBankAccountOverriding.py` menghitung bunga dari saldo `10000`. Rekening tabungan menggunakan suku bunga `3%`, sedangkan deposito menggunakan `5%`, sehingga output bunganya:

```text
Bunga Tabungan: 300.0
Bunga Deposito: 500.0
```

---

Materi praktikum Pemrograman Dasar Lanjutan — Modul 7.
