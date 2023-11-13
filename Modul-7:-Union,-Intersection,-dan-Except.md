# Setup

- Download file berikut ini: 
[Database Modul 7](https://github.com/informatika-itts/modul-perancangan-basis-data/blob/main/source-code-praktikum/praktikum-7/modul7.sql) 
- Buat database modul7 dan import file yang telah didownload

# 1. Union

`UNION` digunakan untuk menggabungkan hasil dari beberapa pernyataan`select` menjadi satu set hasil tunggal. Secara *default*, union akan mengembalikan nilai `DISTINCT`, jika ingin mengembalikan nilai yang duplikat gunakan `UNION ALL`.

```sql
SELECT ...
[UNION [ALL | DISTINCT] 
SELECT ...
[UNION [ALL | DISTINCT] 
SELECT ...]
[ORDER BY column(s)]
```

Nama kolom dari pernyataan `select` pertama akan digunakan sebagai nama kolom yang dikembalikan nilainya.

```sql
SELECT id_pembeli AS 'Ini Tabel 1' FROM pembeli
UNION
SELECT pembeli_id AS 'Ini Tabel 2' FROM pembelian
```

Output:

![demo1](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/12841251-b9b3-4e9d-a87a-b03a3e17c6d1)


`UNION` memiliki aturan yaitu jumlah kolom pada setiap pernyataan `select` harus sama. Berikut adalah contoh penggunaan `UNION` yang salah.

```sql
SELECT id_produk, judul_produk FROM produk
UNION
SELECT produk_id FROM pembelian
```

Contoh penggunaan `UNION` dengan klausa `WHERE`.

```sql
SELECT 'Pembeli' AS TYPE, 
CONCAT (nama_depan,' ',nama_belakang) AS 'Nama' FROM pembeli
WHERE id_pembeli BETWEEN 1 AND 5

UNION

SELECT 'Penjual' AS TYPE,
CONCAT (nama_depan,' ',nama_belakang) FROM penjual
WHERE id_penjual BETWEEN 1 AND 5

ORDER BY Nama ASC;
```

Output:

![demo2](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/03dfbdb8-466d-48ab-800c-8b3577b8bb08)

# 2. Intersection

![Intersection](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/a7b380a8-052a-48b8-8fa4-72e84f65239d)

Berbeda dengan `UNION` yang menggabungkan **seluruh hasil** yang diperoleh dari pernyataan `select`. `INTERSECT` digunakan untuk mengembalikan **semua *records* yang sama** pada seluruh pernyataan `select`.

```sql
(SELECT ...
[INTERSECT [ALL | DISTINCT] 
SELECT ...
[INTERSECT [ALL | DISTINCT] 
SELECT ...])
[ORDER BY column(s)]
```

Nama kolom dari pernyataan `select` pertama akan digunakan sebagai nama kolom yang dikembalikan nilainya.

```sql
SELECT id_pembeli AS 'Ini Tabel 1' FROM pembeli
INTERSECT
SELECT pembeli_id AS 'Ini Tabel 2' FROM pembelian
```

Output:

![demo3](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/e3322423-d2a8-4f06-bb98-36b145802ff5)

Contoh penggunaan `INTERSECT` dengan klausa `WHERE`.

```sql
(SELECT tanggal_lahir FROM penjual
WHERE YEAR(tanggal_lahir) > 1980)
INTERSECT
(SELECT tanggal_lahir FROM pembeli
WHERE YEAR(tanggal_lahir) > 1980)
```

Output:

![demo4](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/824e3041-cf1e-4469-aba7-2c8b6d2cf5ca)


Meskipun menghasilkan record yang sama seperti `INNER JOIN` **dikebanyakan kasus**, `INTERSECT` dan `INNER JOIN` sangatlah berbeda, berikut adalah perbedaan `INTERSECT` dan `INNER JOIN`.

1. Hasil yang dikembalikan.

    `INTERSECT` mengembalikan irisan *records* yang sama dari 2 atau lebih pernyataan `select`. `INNER JOIN` mengembalikan irisan ******records****** yang sama dari 2 atau lebih tabel yang digabungkan. Jadi, `INTERSECT` membandingkan baris-baris dari beberapa hasil `select`, sedangkan `INNER JOIN` membandingkan baris-baris dari beberapa tabel.

2. `INTERSECT` melakukan perbandingan pada semua kolom, `INNER JOIN` melakukan perbandingan pada kolom yang ditentukan.

    `INNER JOIN` hanya akan membandingkan baris-baris dari kolom tanggal lahir karena pengkondisiannya hanya dilakukan untuk kolom tanggal_lahir.

```sql
SELECT pb.tanggal_lahir, pb.nama_depan 
FROM pembeli pb
INNER JOIN penjual pj
ON pb.tanggal_lahir = pj.tanggal_lahir 
#kondisi
WHERE YEAR(pb.tanggal_lahir) = YEAR (pj.tanggal_lahir);
```

Output:

![demo5](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/b850d7ed-d2c3-4dba-a5a1-ae51ff965b00)


`INTERSECT` akan membandingkan seluruh baris-baris dari kedua pernyataan `select` tanpa harus menambahkan suatu pengkondisian.

```sql
(SELECT nama_depan, tanggal_lahir FROM penjual)
INTERSECT
(SELECT nama_depan, tanggal_lahir FROM pembeli)
```

Output:

![demo6](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/18e2dda7-3fd1-40bd-9406-0142efd3affb)


3. `INTERSECT` tidak mengembalikan nilai duplikat, sedangkan `INNER JOIN` mengembalikan nilai duplikat. Pada `INNER JOIN` untuk menghilangkan hasil yang duplikat kita dapat menggunakan `DISTINCT`.
4. `INTERSECT` mengembalikan nilai NULL, sedangkan `INNER JOIN` tidak.

## 3. Except

<img width="560" alt="except" src="https://github.com/informatika-itts/modul-perancangan-basis-data/assets/108219818/4877aba0-3a90-4592-86f7-d1a3d0e91256">

`EXCEPT` pada MariaDB digunakan untuk mengambil *records* dari hasil pertama dari pernyataan `SELECT`, tetapi tidak termasuk *records* yang ada di hasil kedua dari pernyataan `SELECT`.

```sql
(SELECT ...
[EXCEPT [ALL | DISTINCT] 
SELECT ...
[EXCEPT [ALL | DISTINCT] 
SELECT ...])
[ORDER BY column(s)]
```

Contoh penggunaan `EXCEPT`:

```sql
SELECT id_pembeli, nama_pembeli FROM pembeli
EXCEPT
SELECT pembeli_id, nama_pembeli FROM pembelian

```

Output:

```
+------------+-------------------+
| id_pembeli | nama_pembeli      |
+------------+-------------------+
| 3          | John Doe          |
| 4          | Jane Smith        |
+------------+-------------------+

```

Perhatikan bahwa *records* dengan `id_pembeli` 3 dan 4 muncul dalam hasil pertama, tetapi tidak ada dalam hasil kedua. Sebagai hasilnya, *records* ini akan ditampilkan dalam hasil akhir.

Beberapa hal penting yang perlu diperhatikan tentang `EXCEPT`:

- Jumlah kolom pada kedua pernyataan `SELECT` harus sama.
- Hasil `EXCEPT` akan menghilangkan nilai duplikat.
- `EXCEPT` mengembalikan *records* yang ada di hasil pertama, tetapi tidak ada di hasil kedua.
- Hasil `EXCEPT` tidak mengembalikan nilai NULL.

# MariaDB Documentation :

- [https://mariadb.com/kb/en/union/](https://mariadb.com/kb/en/union/)
- [https://mariadb.com/kb/en/intersect/](https://mariadb.com/kb/en/intersect/)
- [https://mariadb.com/kb/en/except/](https://mariadb.com/kb/en/except/)

# Penugasan