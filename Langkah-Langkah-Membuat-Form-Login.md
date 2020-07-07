# Langkah Langkah Membuat form login

## INSTALASI CODEIGNITER (CI3)

1.Download codeigniter sesuai dengan versi php dan mysql yang dimiliki. Disini saya menggunakan codeigniter 3 melalui laman google.

2.Kemudian, setelah file di download. Extract file hasil download, letakkan di document root web yang akan dibuat (misal: htdocs di XAMPP jika menggunakan windows).

3.Setelah itu, test codeigniter dengan membuka browser localhost:8080 atau https://localhost/nama_folder(https://localhost/ci).

## MEMBUAT FORM LOGIN

1.Membuat database dan table terlebih dahulu dengan menggunakan sqlyog ataupun phpmyadmin. Pada tugas ini saya menggunakan sqlyog.
**Nama database : formlogin**
**Nama table : admin**



2.Kemudian, mengaktifkan library database dan library session pada folder codeigniter yang berada di htdocs. 

**application/config/autoload.php**
 


Aktifkan juga helper url.




Karena tadi menggunakan session di codeigniter, maka harus mengisikan encryption key sessionnya pada **application/config/config.php**



3.Menghubungkan codeigniter dengan Mysql. Melakukan pengaturan koneksi database pada Codeigniter dengan membuka file pada **application/config/database.php** dan isikan formlogin pada atribut database sesuai dengan nama database yang sudah di buat pada Mysql.
Pada bagian _hostname = ‘localhost’_, _username = ‘root’_, password kosongkan saja, kemudian _database = ‘formlogin’_.



4.Kemudian, membuat sebuah controller dengan nama **login.php** yang digunakan untuk menampilkan form login dan melakukan verifikasi/authentikasi username dan password admin yang dimasukkan, serta fungsi untuk logout. 
Pada file **application/controllers/login.php**



Fungsi construct adalah fungsi yang pertama kali dijalankan pada saat class di jalankan. Fungsi contruct diisi dengan file **m_login.php** pada langkah selanjunya.

5.Pada bagian ini kita membuat file **v_login.php** untuk fungsi pada index di login.php yang digunakan untuk mengload atau membuat view. Di file view v_login.php yang akan menampilkan from loginnya, di file ini berisi html dan css.
**application/views/v_login.php**



Tampilan dari form login



Pada form login diatas kita mengarahkan untuk aksi loginnya ke fungsi aksi_login di **controller/login.php**. 


Kemudian data username dan password yang dikirim lalu dimasukkan ke dalam array agar dikirim ke **models/m_login**. Username dan password tersebut adalah data yang telah dibuat pada Mysql.

6.Selanjutnya, untuk menampilkan data dari table admin dengan membuat file baru  dengan nama **m_login.php** pada application/models.
**application/models/m_login.php**



7.Setelah itu, untuk mengecek username dan password yang dimasukkan benar, maka kita buat session **nama** berisi _$username_ dan session status _“login”_ yang akan diredirect ke halaman home pada controller admin. Jika username dan password salah maka akan ditampilkan pesan alert **“username dan password salah !”** dan akan tetap berada di halaman login.



8.Membuat controller untuk file admin.php.
**application/controllers/admin.php**



Pada bagian construct untuk mengecek session status/ mendeteksi apakah admin/user sudah login atau belum. Apabila admin/user sudah berhasil login maka otomatis user sudah memiliki session login, dan apabila admin/user belum berhasil login maka akan diredirect ke halaman login lagi.


9.Membuat halaman admin yang akan digunakan pada fungsi index di controller admin.php. Membuat file **v_admin.php** pada **application/views/v_admin.php**



Pada file **v_admin.php** ini juga membuat link/tombol logout, jadi jika diklik akan diredirect pada fungsi logout pada controller **login.php**.



Fungsi **$this->session->sess_destroy();** digunakan untuk menghapus semua session dan login dengan codeigniter.

10.Tampilan form login 
Tampilan form login saat data username dan password yang dimasukkan benar maka diredirect ke halaman home. Isikan username dan password sesuai dengan data pada mysql


Kemudian klik login maka akan diredirect e halaman home.


Lalu untuk keluar dari home klik tombol logout, setelah klik tombol logout maka akan diredirect ke halaman login sesuai dengan fungsi logout pada file controller/login.php.

Tampilan form login saat data username dan password yang dimasukkan salah/tidak sesuai dengan data Mysql maka akan ditampilkan pesan alert “username dan password salah !” dan akan tetap berada di halaman login.


Kemudian klik login dengan username sesuai pada data Mysql sedangkan password salah.


Klik Ok, maka akan tetap berada di halaman login.




## Cara Upload Project buku-alamat ke github

1.Buka file project buku-alamat tersebut, kemudian klik kanan pilih gitbash here.
2.kemudian akan muncul tampilan dari cmd gitbash, ketikan perintah berikut :
**git init**

**git add .**

**git status**

**git commit -m "formlogin"**

 **git remote add origin https://github.com/inanur-ast/Formlogin_1800016023.git**

**git push -u origin master**

jika ada keterangan "done" pada langkah ini maka project buku-alamat tersebut sudah ke push digithub dan untuk memastikan apakah sudah ke push atau belum dapat diperiksa pada alamat github.


