# Agenda
* Pengenalan Golang Database
* Package database
* Membuat Koneksi Database
* Eksekusi Perintah SQL
* SQL Injection
* Prepare Statement
* Database Transaction

# Pengenalan Package Database
* Bahasa pemrograman Go-Lang secara default memiliki sebuah package bernama database.
* Package database adalah package yang berisikan kumpulan standard interface yang menjadi standard untuk berkomunikasi ke database.
* Hal ini menjadikan kode program yang kita buat untuk mengakses jenis database apapun bisa menggunakan kode yang sama.
* Yang berbeda hanya kode SQL yang perlu kita gunakan sesuai dengan database yang kita gunakan.

# Cara Kerja Package Database (Gambar)

# MySQL
* Pada materi kali ini kita akan menggunakan MySQL sebagai Database Management System.
* Jadi pastikan teman-teman sudah mengerti tentang MySQL.

# Database Driver
* Sebelum kita membuat kode program menggunakan database di Go-Lang, Terlebih dahulu kita wajib menambahkan driver database nya.
* Tanpa driver database, maka package database di Go-Lang tidak mengerti apapun, karena hanya berisi kontrak interface saja.
* https://golang.org/s/slqdrivers

# Menambah Module Database MySQL(Gambar)

# Import Package MySQL (Gambar)

# Membuat Koneksi ke Database
* Hal yang pertama akan kita lakukan ketika membuat aplikasi yang akan menggunakan database adalah melakukan ke database nya.
* Untuk melakukan koneksi ke database di Golang,kita bisa membuat object sql.DB menggunakan function sq.Open(driver,dataSourceName).
* Untuk menggunakan database MySQL,kita bisa menggunakan driver "mysql"
* Sedangkan untuk dataSourceName, tiap database biasanya punya cara penulisan masing-masing,misal ddi MySQL,kita bisa menggunakan dataSourceName seperti dibawah ini :
  > username:password@tcp(host:port)/database_name
* Jika object sql.DB sudah tidak digunakan lagi, disarankan untuk menutupnya menggunakan function Close()

# Kode : Membuka Koneksi ke Database (gambar)

# Praktek (Gambar)


