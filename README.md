# Modul 7: Inheritance dan Method Overriding

Project ini berisi contoh dan latihan Python untuk mempelajari pemrograman berorientasi objek (OOP), khususnya **inheritance** (pewarisan) dan **method overriding** (penimpaan metode).

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh dalam folder ini, diharapkan pembaca dapat:

- memahami hubungan antara class dan object;
- membuat class turunan yang mewarisi atribut dan method dari class induk;
- menggunakan `__init__()` untuk mengisi data object;
- menggunakan `super()` untuk memanggil method milik class induk;
- mengganti perilaku method dengan overriding;
- memahami contoh sederhana polimorfisme dan keterbatasan overloading method di Python.

## Konsep utama

### Class dan object

**Class** adalah cetakan untuk membuat object. **Object** adalah hasil yang dibuat dari class. Method adalah fungsi yang ditulis di dalam class. Parameter `self` merujuk ke object yang sedang menjalankan method.

### Inheritance

Inheritance memungkinkan class turunan menggunakan perilaku dan data dari class induk. Contohnya, `Dog` dapat mewarisi perilaku umum dari `Animal`. Class turunan juga bisa menambahkan kemampuan khususnya sendiri.

### `__init__()` dan `super()`

`__init__()` dijalankan ketika object dibuat dan biasanya digunakan untuk mengisi atribut awal. `super()` membantu class turunan memanggil method class induk, misalnya untuk menggunakan kembali `__init__()` induk.

### Method overriding

Overriding terjadi ketika class turunan membuat method dengan nama yang sama seperti method di class induk. Python menjalankan versi yang sesuai dengan object yang digunakan. Jika method turunan juga perlu menjalankan perilaku induknya, panggil method induk melalui `super()`.

### Polimorfisme

Polimorfisme berarti pemanggilan method yang sama dapat menghasilkan perilaku berbeda bergantung pada object-nya. Contohnya, beberapa jenis akun bank dapat memiliki method `get_interest_rate()` yang sama, tetapi masing-masing memberikan suku bunga berbeda.

### Overloading method di Python

Mendefinisikan method bernama sama berulang kali di dalam satu class tidak membuat Python memilih method berdasarkan jumlah parameter. Definisi terakhir akan menggantikan definisi sebelumnya. Parameter default, seperti `c=0`, dapat digunakan ketika sebuah method perlu menerima pilihan jumlah argumen.

## Daftar file

| File | Materi |
| --- | --- |
| `KonsepInheritance.py` | Contoh dasar class turunan yang mewarisi method dari class induk. |
| `SingleInheritance.py` | Pewarisan satu tingkat: `Bird` mewarisi `Animal`. |
| `PewarisanBertingkat.py` | Pewarisan bertingkat: `Penguin` mewarisi kemampuan dari `Bird` dan `Animal`. |
| `SubclassdariSuperclass.py` | Contoh subclass menggunakan method superclass dan menambahkan method sendiri. |
| `LatihanInheritance.py` | `Student` dan `Teacher` mewarisi data dan method dari `Person`; menggunakan `__init__()` dan `super()`. |
| `KonsepOverriding.py` | Subclass mengganti method `sound()` milik superclass. |
| `LatihanOverriding.py` | `Student` dan `Teacher` memiliki implementasi `greet()` masing-masing. |
| `OverridingMetode.py` | Overriding yang tetap menjalankan method induk menggunakan `super()`. |
| `MetodeSuper().py` | Contoh `Vehicle` dan `Car` yang menggunakan constructor serta method induk. |
| `StudiKasusOverriding.py` | Jenis akun bank memberikan suku bunga berbeda dengan overriding. |
| `TugasBankAccountOverriding.py` | Menghitung bunga dengan method akun yang sama tetapi suku bunga berbeda. |
| `TokoOnlineInheritance.py` | `Electronic` dan `Clothing` mewarisi informasi umum dari `Product`. |
| `TugasInheritance.py` | `Book` dan `Laptop` mewarisi informasi produk dan menambahkan data masing-masing. |
| `OverloadingTidakDidukungPython.py` | Menjelaskan definisi method bernama sama, `TypeError`, dan penggunaan parameter default. |

## Menjalankan program

Pastikan Python sudah terpasang, lalu buka terminal di folder project dan jalankan satu file, misalnya:

```bash
python KonsepInheritance.py
```

Contoh lain:

```bash
python TugasBankAccountOverriding.py
```

Setiap file adalah contoh yang dapat dijalankan secara terpisah. Program akan membuat object dan menjalankan pemanggilan method yang ditulis di bagian bawah file.

## Urutan belajar yang disarankan

1. Mulai dari `KonsepInheritance.py` dan `SingleInheritance.py`.
2. Pelajari pewarisan bertingkat di `PewarisanBertingkat.py`.
3. Lanjutkan ke `KonsepOverriding.py` dan `OverridingMetode.py`.
4. Pelajari constructor dan `super()` di `LatihanInheritance.py` serta `MetodeSuper().py`.
5. Coba contoh penerapan di `TokoOnlineInheritance.py`, `TugasInheritance.py`, dan `TugasBankAccountOverriding.py`.
6. Akhiri dengan `OverloadingTidakDidukungPython.py`.

Saat mencoba, ubah nilai yang diberikan ketika object dibuat, jalankan kembali program, dan perhatikan method mana yang dipanggil serta data apa yang ditampilkan.
