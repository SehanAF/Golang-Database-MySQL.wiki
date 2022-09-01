# Agenda
* Pengenalan Golang Database
* Package database
* Membuat Koneksi Database
* Eksekusi Perintah SQL
* SQL Injection
* Prepare Statement
* Database Transaction

# A. Pengenalan Package Database
* Bahasa pemrograman Go-Lang secara default memiliki sebuah package bernama database.
* Package database adalah package yang berisikan kumpulan standard interface yang menjadi standard untuk berkomunikasi ke database.
* Hal ini menjadikan kode program yang kita buat untuk mengakses jenis database apapun bisa menggunakan kode yang sama.
* Yang berbeda hanya kode SQL yang perlu kita gunakan sesuai dengan database yang kita gunakan.

## A.1. Cara Kerja Package Database (Gambar)

## A.2. MySQL
* Pada materi kali ini kita akan menggunakan MySQL sebagai Database Management System.
* Jadi pastikan teman-teman sudah mengerti tentang MySQL.

## A.3. Database Driver
* Sebelum kita membuat kode program menggunakan database di Go-Lang, Terlebih dahulu kita wajib menambahkan driver database nya.
* Tanpa driver database, maka package database di Go-Lang tidak mengerti apapun, karena hanya berisi kontrak interface saja.
* https://golang.org/s/slqdrivers

## A.4. Menambah Module Database MySQL(Gambar)

## A.5. Import Package MySQL (Gambar)

## A.6. Membuat Koneksi ke Database
* Hal yang pertama akan kita lakukan ketika membuat aplikasi yang akan menggunakan database adalah melakukan ke database nya.
* Untuk melakukan koneksi ke database di Golang,kita bisa membuat object sql.DB menggunakan function sq.Open(driver,dataSourceName).
* Untuk menggunakan database MySQL,kita bisa menggunakan driver "mysql"
* Sedangkan untuk dataSourceName, tiap database biasanya punya cara penulisan masing-masing,misal ddi MySQL,kita bisa menggunakan dataSourceName seperti dibawah ini :
  > username:password@tcp(host:port)/database_name
* Jika object sql.DB sudah tidak digunakan lagi, disarankan untuk menutupnya menggunakan function Close()

## A.7. Kode : Membuka Koneksi ke Database (gambar)

## A.8. Praktek (Gambar)

## A.9. Eksekusi Perintah SQL
* Saat membuat aplikasi menggunakan database, sudah pasti kita ingin berkomunikasi dengan database menggunakan perintah SQL.
* Di Golang juga menyediakan function yang bisa kita gunakan untuk mengirim perintah SQL ke database menggunakan funtion (DB)ExecContext(context, sql, params).
* Ketika mengirim perintah SQL, kita butuh mengirimkan context, dan seperti yang sudah pernah kita pelajari di course Golang Context, dengan context, kita bisa mengirim siyyal cancel jika kita ingin membatalkan pengiriman perintah SQL.

## A.10. Kode : Membuat Table Customer (gambar)

## A.11. Praktek (gambar)

## A.12. Kode : Mengirim Perintah SQL Insert (Gambar)

## A.13. Praktek (gambar)

## A.14. Query SQL 
* Untuk operasi SQL yang tidak membutuhkan hasil, kita bisa menggunakan perintah Exec, namun jika kita membutuhkan result, seperti SELECT SQL, kita bisa menggunakan funtion yang berbeda.
* Function untuk melakukan query ke database, bisa menggunakan function (DB)QueryContext(context, sql, params).

## A.15. Kode : Query SQL (gambar)

## A.16. Rows 
* Hasil Query function adalah sebuah data structs sql.Rows
* Rows digunakan untuk melakukan iterasi terhadap hasil dari query.
* Kita bisa menggunakan funtion(Rows)Next()(boolean) untuk melakukan iterasi terhadap data hasil query, jika return data false, artinya sudah tidak ada data lagi di dalam result.
* Untuk membaca tiap data, kita bisa menggunakan(Rows)Scan(columns...)
* Dan jangan lupa, setelah menggunakan Rows, jangan lupa untuk menutupnya menggunakan (Rows)Close().
* Kode : Rows (gambar)

## A.17. Tipe Data Column
* Sebelumnya kita hanya membuat table dengan tipe data di kolom nya berupa VARCHAR.
* Unutk VARCHAR di database, biasanya kita gunakan String di Golang.
* Bagaimana dengan tipe data yang lain?
* Apa representasinya di Golang, misal tipe data timestamp, date dan lain-lain.

## A.18.Kode : Alter Table Customer (gambar)

## A.19. Mapping Tipe Data (gambar)

## A.20. Kode : Insert Data Customer (gambar)

## A.21. Kode : Query SQL(1) (gambar)

## A.22. Kode : Query SQL(2) (gambar)

## A.23. Error Tipe Data Date (gambar)

## A.24. Kode : Get Connection (gambar)

## A.25. Nullable Type
* Golang database tidak mengerti dengan tipe data NULL di database
* Oleh karena itu, khusus untuk kolom yang bisa NULL di database, akan jadi masalah jika kita melakukan Scan secara bulat-bulat menggunakan tipe data representasinya di Golang.

## A.26. Kode : Insert Data Null (gambar)

## A.27. Error Data Null (gambar)

## A.28. Tipe Data Nullable (gambar)

## A.29. Kode : Tipe Data Nullable (gambar)

## A.30. Kode : Mengecek Null Atau Tidak (gambar)

## A.31. SQL Dengan Parameter
* Saat membuat aplikasi, kita tidak mungkin akan melakukan hacode perintah SQL di Golang kita
* Biasanya kita akan menerima input data dari user, lalu embuat perintah SQL dari input user, dan mengirimnya menggunakan perintah SQL.

## A.32. Kode : Query SQL dengan Parameter (gambar)

## A.33. SQL Injection
* SQL Injection adalah sebuah teknik yang menyalahgunakna sebuah celah keamanan yang terjadi dalam lapisan basis data sebuah aplikasi.
* Biasa, SQL Injection dilakukan dengan mengirim input dari user dengan perintah yang salah, sehinga menyebabkan hasil SQL yang kita busat menjadi tidak valid.
* SQL Injection sangat berbahaya, jika sampai kita salah membuat SQL, bisa jadi data kita tidak aman.

## A.34. Solusinya?
* Jangan membuat query SQL secara manual dengan menggabungkan String secara bulat-bulat.
* Jika kita membutuhkan parameter ketika membuat SQL, kita bisa menggunakan function Execute atau Query dengan parameter yang akan kita bahas di chapter selanjutnya.

## A.35. SQL Dengan Parameter
* Sekarang kita sudah tahu bahanya SQL Injection jika menggabungkan string ketika membuat query
* Jika ada kebutuhan seperti itu, sebenarnya function Exec dan Query memiliki parameter tambahan yang bisa kita gunakan mensubtitusi parameter dari function tersebut ke SQL query yang kita buat.
* Untuk menandai sebuah SQL membutuhkan parameter, kita bisa gunakan karakter?(tanda tanya)

## A.36. Contoh SQL
* SELECT username FROM user WHERE username = ? AND password = ? LIMIT 1
* INSERT INTO user(username, password) VALUES (?,?)
* Dan lain-lain.

## A.37. Kode : Query Dengan Parameter (gambar)

## A.38. Kode : Exec Dengan Parameter (gambar)

## A.39. Auto Increment
* Kadang kita membuat sebuah table dengan id auto increment
* Dan kadang pula, kita ingin mengambil data id yang sudah kita insert ke dalam MySQL
* Sebenarnya kita bisa melakukan query ulang ke database menggunakan **SELECT LAS_INSERT_ID()**
* Tapi untuknya Golang ada cara yang lebih mudah
* Kita bisa menggunakan function **(Result) LastInsertId()** untuk mendapatkan id terakhir yang dibuat secara auto increment
* Result adalah object yang dikembalikan ketika kita menggunakan function Exec.

## A.40. Kode : Membuat Table (gambar)

## A.41. Kode : (Result) LastInsertedId() (gambar)

