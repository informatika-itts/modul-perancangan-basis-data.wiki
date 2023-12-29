Artikel ini berisi langkah-langkah untuk melakukan pembenahan pada masalah MySql Shutdown pada xampp di operating system windows.

# Matikan Xampp terlebih dahulu

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/6f403896-e560-45b5-a1f7-47ad40db4cf4)

# Pergi ke folder direktori installasi xampp
klik explorer pada xampp, maka selanjutnya kamu akan diarahkan ke folder installasi xampp

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/857acece-69ef-4185-a164-fe64f72c5132)

berikut adalah tampilan foldernya

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/db3a6882-3c3b-4a5f-9b72-0ce00bcdc556)

# Cari folder bernama MySql kemudian buka folder tersebut
berikut adalah tampilan dari folder MySql

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/77042f91-3765-4cdc-8763-49fc209a3df9)

# Ganti nama folder data menjadi data_old
before

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/95817d51-e1de-41bb-8241-72c1f382180d)

after

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/e7911b9a-d503-4f44-a9e4-2525e2fa75d2)

maka tampilan akhir folder MySql harus seperti ini

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/412bc330-a92d-4b6e-8bd2-94193de2f092)

# Buka folder bernama backup
pada folder ini berisi backup dari init file phpmyadmin, jadi jika mengalami kegagalan folder backup siap membantu. jadi pastikan jangan pernah merubah apapun di folder backup.

tampilan folder backup
![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/4c62cbe0-edeb-4483-9f89-4e4fdc6bd64a)

# Copy semua file dan folder yang ada pada folder backup kecuali file bernama ibdata1

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/9b349226-8db2-4026-b2cb-1901f24ae44f)

# kembali ke folder MySql dan buatlah folder bernama data
pastikan menggunakan huruf kecil semua, dan tidak ada tambahan karakter apapun
![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/053593e0-f4d9-4d3d-a808-34e9b5bff457)

# Paste hasil copy dari folder backup ke folder data
maka tampilan dari folder data akan seperti ini

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/d8b0f50c-4217-4524-84c4-8b36dab7e72d)

# Copy semua file dan folder yang ada pada data old
pergi ke folder data_old yang berada pada folder MySql dan copy semua file yang ada disana. ini bertujuan untuk mengembalikan database yang telah kamu buat

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/ffe89739-4246-4091-8f1c-9b7060af0a69)

# kemudian paste ke folder data
jika terdapat peringatan pilih skip these files

![Screenshot 2023-12-29 090625](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/0fa35ab1-c8ce-46f4-9fc4-756e6d685e5e)

maka tampilan akhirnya seperti ini

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/b7f12ef6-5aeb-4dfc-b836-182c3dc80804)

# kemudian kamu bisa coba jalankan xamppnya kembali
jika masih error maka bisa coba restart laptop kalian terlebih dahulu. kemudian nyalakan lagi xamppnya

![image](https://github.com/informatika-itts/modul-perancangan-basis-data/assets/142095595/eb0c4759-11b3-448f-9777-ba89bd105d9b)

# Login
pada saat kalian login ke phpmyadmin maka username dan password kalian akan tereset dan kembali menjadi berikut:
username = root
password = 

jadi dengan user root dan password dikosongkan atau kosong, kemudian bisa tekan login dan kalian akan masuk ke phpmyadmin kamu





