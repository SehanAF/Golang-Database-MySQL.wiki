# Agenda
* Pengenalan Golang Database
* Package database
* Membuat Koneksi Database
* Eksekusi Perintah SQL
* SQL Injection
* Prepare Statement
* Database Transaction

# 1. Pengenalan Package Database
* Bahasa pemrograman Go-Lang secara default memiliki sebuah package bernama database.
* Package database adalah package yang berisikan kumpulan standard interface yang menjadi standard untuk berkomunikasi ke database.
* Hal ini menjadikan kode program yang kita buat untuk mengakses jenis database apapun bisa menggunakan kode yang sama.
* Yang berbeda hanya kode SQL yang perlu kita gunakan sesuai dengan database yang kita gunakan.

# 2. Cara Kerja Package Database (Gambar)

# 3. MySQL
* Pada materi kali ini kita akan menggunakan MySQL sebagai Database Management System.
* Jadi pastikan teman-teman sudah mengerti tentang MySQL.

# 4. Database Driver
* Sebelum kita membuat kode program menggunakan database di Go-Lang, Terlebih dahulu kita wajib menambahkan driver database nya.
* Tanpa driver database, maka package database di Go-Lang tidak mengerti apapun, karena hanya berisi kontrak interface saja.
* https://golang.org/s/slqdrivers

# 5. Menambah Module Database MySQL(Gambar)

# 6. Import Package MySQL (Gambar)

# 7. Membuat Koneksi ke Database
* Hal yang pertama akan kita lakukan ketika membuat aplikasi yang akan menggunakan database adalah melakukan ke database nya.
* Untuk melakukan koneksi ke database di Golang,kita bisa membuat object sql.DB menggunakan function sq.Open(driver,dataSourceName).
* Untuk menggunakan database MySQL,kita bisa menggunakan driver "mysql"
* Sedangkan untuk dataSourceName, tiap database biasanya punya cara penulisan masing-masing,misal ddi MySQL,kita bisa menggunakan dataSourceName seperti dibawah ini :
  > username:password@tcp(host:port)/database_name
* Jika object sql.DB sudah tidak digunakan lagi, disarankan untuk menutupnya menggunakan function Close()

# 8. Kode : Membuka Koneksi ke Database (gambar)

# 9. Praktek (Gambar)

# 10. Eksekusi Perintah SQL
* Saat membuat aplikasi menggunakan database, sudah pasti kita ingin berkomunikasi dengan database menggunakan perintah SQL.
* Di Golang juga menyediakan function yang bisa kita gunakan untuk mengirim perintah SQL ke database menggunakan funtion (DB)ExecContext(context, sql, params).
* Ketika mengirim perintah SQL, kita butuh mengirimkan context, dan seperti yang sudah pernah kita pelajari di course Golang Context, dengan context, kita bisa mengirim siyyal cancel jika kita ingin membatalkan pengiriman perintah SQL.

# Kode : Membuat Table Customer (gambar)

# Praktek (gambar)

# Kode : Mengirim Perintah SQL Insert (Gambar)

# Praktek (gambar)

# Query SQL 
* Untuk operasi SQL yang tidak membutuhkan hasil, kita bisa menggunakan perintah Exec, namun jika kita membutuhkan result, seperti SELECT SQL, kita bisa menggunakan funtion yang berbeda.
* Function untuk melakukan query ke database, bisa menggunakan function (DB)QueryContext(context, sql, params).

# Kode : Query SQL (gambar)

# Rows 
* Hasil Query function adalah sebuah data structs sql.Rows
* Rows digunakan untuk melakukan iterasi terhadap hasil dari query.
* Kita bisa menggunakan funtion(Rows)Next()(boolean) untuk melakukan iterasi terhadap data hasil query, jika return data false, artinya sudah tidak ada data lagi di dalam result.
* Untuk membaca tiap data, kita bisa menggunakan(Rows)Scan(columns...)
* Dan jangan lupa, setelah menggunakan Rows, jangan lupa untuk menutupnya menggunakan (Rows)Close().

* Kode : Rows (gambar)

# Tipe Data Column
* Sebelumnya kita hanya membuat table dengan tipe data di kolom nya berupa VARCHAR.
* Unutk VARCHAR di database, biasanya kita gunakan String di Golang.
* Bagaimana dengan tipe data yang lain?
* Apa representasinya di Golang, misal tipe data timestamp, date dan lain-lain.

# Kode : Alter Table Customer (gambar)

# Mapping Tipe Data (gambar)

# Kode : Insert Data Customer (gambar)

# Kode : Query SQL(1) (gambar)

