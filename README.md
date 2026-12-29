# Modul 9: Operator Overloading di Python

Project ini berisi contoh **operator overloading**. Artinya, kita dapat mengatur
agar operator seperti `+`, `-`, `*`, dan `/` bisa digunakan pada objek yang
kita buat sendiri.

Contohnya, Python sudah mengerti cara menjumlahkan angka (`2 + 3`). Tetapi
Python belum tahu cara menjumlahkan dua objek vektor atau dua pecahan. Kita
mengajarkannya melalui metode khusus yang namanya diawali dan diakhiri dua
garis bawah, seperti `__add__`.

## Yang perlu disiapkan

- Python 3
- Editor teks atau terminal

Semua contoh menggunakan fitur bawaan Python, jadi tidak perlu memasang paket
tambahan.

## Cara menjalankan

Buka terminal di folder project ini, lalu jalankan salah satu file, misalnya:

```bash
python MagicMethodsOverloadOperator.py
```

Jika perintah `python` tidak dikenali, coba gunakan `py` di Windows:

```bash
py MagicMethodsOverloadOperator.py
```

Setiap file adalah contoh terpisah. Jalankan file yang ingin dipelajari satu
per satu.

## Isi project

| File | Materi |
|---|---|
| `MagicMethodsOverloadOperator.py` | Penjumlahan dan pengurangan vektor 2D menggunakan `__add__` dan `__sub__`. |
| `Latihan_OperatorOverloadingVektor3D.py` | Penjumlahan dan pengurangan vektor 3D, serta perkalian vektor dengan angka (*scalar*). |
| `ObjekMenggunakanOperator.py` | Contoh penggunaan `__mul__` dan `__truediv__` pada objek `Matrix`. Contoh ini menyimpan satu angka, bukan matriks baris-kolom. |
| `StudiKasus.py` | Penjumlahan, pengurangan, dan perkalian bilangan kompleks. |
| `Tugas_KelasBilanganRasional.py` | Operasi pecahan: penjumlahan, pengurangan, perkalian, pembagian, dan penyederhanaan. |

## Metode khusus yang dipakai

| Ekspresi | Metode yang dipanggil |
|---|---|
| `objek_a + objek_b` | `objek_a.__add__(objek_b)` |
| `objek_a - objek_b` | `objek_a.__sub__(objek_b)` |
| `objek_a * objek_b` | `objek_a.__mul__(objek_b)` |
| `objek_a / objek_b` | `objek_a.__truediv__(objek_b)` |
| `print(objek)` | `objek.__str__()` |

`self` merujuk ke objek di sebelah kiri operator, sedangkan `other` biasanya
merujuk ke objek di sebelah kanan. Metode operator pada contoh-contoh ini
membuat dan mengembalikan objek hasil yang baru.

## Contoh sederhana

```python
v1 = Vector(2, 3)
v2 = Vector(1, 5)

print(v1 + v2)
```

Saat Python membaca `v1 + v2`, Python memanggil `v1.__add__(v2)`. Metode itu
menjumlahkan komponen yang sejenis, sehingga hasilnya adalah `Vector(3, 8)`.

## Saran belajar

1. Mulai dari `MagicMethodsOverloadOperator.py` untuk memahami pola class dan
   metode `__add__`.
2. Lanjutkan ke contoh vektor 3D untuk melihat operasi yang sama dengan satu
   komponen tambahan.
3. Pelajari `StudiKasus.py` dan `Tugas_KelasBilanganRasional.py` untuk melihat
   bagaimana aturan matematika diterapkan di dalam metode operator.
4. Coba ubah angka pada bagian pembuatan objek, jalankan lagi, lalu amati
   perubahan hasilnya.

Beberapa contoh hanya menangani input yang sesuai dengan bentuk objeknya.
Misalnya, operasi vektor mengharapkan objek vektor lain, dan pembagian pecahan
tidak bisa menggunakan pecahan bernilai nol sebagai pembagi.
