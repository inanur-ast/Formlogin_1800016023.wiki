# Langkah Langkah Membuat form login

## INSTALASI CODEIGNITER (CI3)

1.Download codeigniter sesuai dengan versi php dan mysql yang dimiliki. Disini saya menggunakan codeigniter 3 melalui laman google.

2.Kemudian, setelah file di download. Extract file hasil download, letakkan di document root web yang akan dibuat (misal: htdocs di XAMPP jika menggunakan windows).

3.Setelah itu, test codeigniter dengan membuka browser localhost:8080 atau https://localhost/nama_folder (https://localhost/ci).

## MEMBUAT FORM LOGIN

1.Membuat database dan table terlebih dahulu dengan menggunakan sqlyog ataupun phpmyadmin. Pada tugas ini saya menggunakan sqlyog.
**Nama database : formlogin**
**Nama table : admin**

![1](https://user-images.githubusercontent.com/62318055/86802036-d3437280-c09e-11ea-8ba3-47263918ba6d.PNG)

2.Kemudian, mengaktifkan library database dan library session pada folder codeigniter yang berada di htdocs. 

**application/config/autoload.php**
 
![3](https://user-images.githubusercontent.com/62318055/86802039-d4749f80-c09e-11ea-8367-2687819fd99f.PNG)

Aktifkan juga helper url.


![4](https://user-images.githubusercontent.com/62318055/86802052-d63e6300-c09e-11ea-8088-4774872c5945.PNG)

Karena tadi menggunakan session di codeigniter, maka harus mengisikan encryption key sessionnya pada **application/config/config.php**

![5](https://user-images.githubusercontent.com/62318055/86802054-d6d6f980-c09e-11ea-9ada-fa52263ef5da.PNG)

3.Menghubungkan codeigniter dengan Mysql. Melakukan pengaturan koneksi database pada Codeigniter dengan membuka file pada **application/config/database.php** dan isikan formlogin pada atribut database sesuai dengan nama database yang sudah di buat pada Mysql.
Pada bagian _hostname = ‘localhost’_, _username = ‘root’_, password kosongkan saja, kemudian _database = ‘formlogin’_.

![8](https://user-images.githubusercontent.com/62318055/86802075-d9395380-c09e-11ea-87a7-1f0408487f58.PNG)

4.Kemudian, membuat sebuah controller dengan nama **login.php** yang digunakan untuk menampilkan form login dan melakukan verifikasi/authentikasi username dan password admin yang dimasukkan, serta fungsi untuk logout. 
Pada file **application/controllers/login.php**

![6](https://user-images.githubusercontent.com/62318055/86802064-d76f9000-c09e-11ea-87e6-cd9a1a0c27ce.PNG)

Fungsi construct adalah fungsi yang pertama kali dijalankan pada saat class di jalankan. Fungsi contruct diisi dengan file **m_login.php** pada langkah selanjunya.

5.Pada bagian ini kita membuat file **v_login.php** untuk fungsi pada index di login.php yang digunakan untuk mengload atau membuat view. Di file view v_login.php yang akan menampilkan from loginnya, di file ini berisi html dan css.
**application/views/v_login.php**

![v_login](https://user-images.githubusercontent.com/62318055/86802031-d2124580-c09e-11ea-9dac-0f3d060456ae.PNG)

Tampilan dari form login

![10](https://user-images.githubusercontent.com/62318055/86802080-d9d1ea00-c09e-11ea-92b1-f8bf2c7d26da.PNG)

Pada form login diatas kita mengarahkan untuk aksi loginnya ke fungsi aksi_login di **controller/login.php**. 

![aksi_login](https://user-images.githubusercontent.com/62318055/86802087-db031700-c09e-11ea-92fb-1a2498bff66b.PNG)

Kemudian data username dan password yang dikirim lalu dimasukkan ke dalam array agar dikirim ke **models/m_login**. Username dan password tersebut adalah data yang telah dibuat pada Mysql.

6.Selanjutnya, untuk menampilkan data dari table admin dengan membuat file baru  dengan nama **m_login.php** pada application/models.
**application/models/m_login.php**

![m_login](https://user-images.githubusercontent.com/62318055/86802023-cf175500-c09e-11ea-857c-f8361c565a65.PNG)

7.Setelah itu, untuk mengecek username dan password yang dimasukkan benar, maka kita buat session **nama** berisi _$username_ dan session status _“login”_ yang akan diredirect ke halaman home pada controller admin. Jika username dan password salah maka akan ditampilkan pesan alert **“username dan password salah !”** dan akan tetap berada di halaman login.

![cek](https://user-images.githubusercontent.com/62318055/86802091-db9bad80-c09e-11ea-9a23-74e87e1e06ec.PNG)

8.Membuat controller untuk file admin.php.
**application/controllers/admin.php**

![admin](https://user-images.githubusercontent.com/62318055/86802083-da6a8080-c09e-11ea-8035-8642441ae774.PNG)

Pada bagian construct untuk mengecek session status/ mendeteksi apakah admin/user sudah login atau belum. Apabila admin/user sudah berhasil login maka otomatis user sudah memiliki session login, dan apabila admin/user belum berhasil login maka akan diredirect ke halaman login lagi.


9.Membuat halaman admin yang akan digunakan pada fungsi index di controller admin.php. Membuat file **v_admin.php** pada **application/views/v_admin.php**

![v_admin](https://user-images.githubusercontent.com/62318055/86802029-d0e11880-c09e-11ea-8b35-7ed8aac4088d.PNG)

Pada file **v_admin.php** ini juga membuat link/tombol logout, jadi jika diklik akan diredirect pada fungsi logout pada controller **login.php**.

![logout](https://user-images.githubusercontent.com/62318055/86802021-ce7ebe80-c09e-11ea-8554-14fc7093580e.PNG)

Fungsi **$this->session->sess_destroy();** digunakan untuk menghapus semua session dan login dengan codeigniter.

10.Tampilan form login 
Tampilan form login saat data username dan password yang dimasukkan benar maka diredirect ke halaman home. Isikan username dan password sesuai dengan data pada mysql

![hasil1](https://user-images.githubusercontent.com/62318055/86802013-cc1c6480-c09e-11ea-8a87-2173e95f2af9.PNG)

Kemudian klik login maka akan diredirect e halaman home.

![hasil2](https://user-images.githubusercontent.com/62318055/86802017-cd4d9180-c09e-11ea-9122-89577fdea04f.PNG)

Lalu untuk keluar dari home klik tombol logout, setelah klik tombol logout maka akan diredirect ke halaman login sesuai dengan fungsi logout pada file controller/login.php.

![log](https://user-images.githubusercontent.com/62318055/86990566-10a31f80-c1c7-11ea-8424-5df70346f797.PNG)

Tampilan form login saat data username dan password yang dimasukkan salah/tidak sesuai dengan data Mysql maka akan ditampilkan pesan alert “username dan password salah !” dan akan tetap berada di halaman login.

![salah1](https://user-images.githubusercontent.com/62318055/86802024-cfafeb80-c09e-11ea-95c2-62096fe0ca2d.PNG)

Kemudian klik login dengan username sesuai pada data Mysql sedangkan password salah.

![salah2](https://user-images.githubusercontent.com/62318055/86802027-d0488200-c09e-11ea-9305-cef08aa2594b.PNG)

Klik Ok, maka akan tetap berada di halaman login dan mengulangi login dengan memasukkan username dan password sampai benar.

![log](https://user-images.githubusercontent.com/62318055/86990566-10a31f80-c1c7-11ea-8424-5df70346f797.PNG)


## Cara Upload Project buku-alamat ke github

1.Buka file project buku-alamat tersebut, kemudian klik kanan pilih gitbash here.
2.kemudian akan muncul tampilan dari cmd gitbash, ketikan perintah berikut :

**git init**

![git init](https://user-images.githubusercontent.com/62318055/86801985-c58ded00-c09e-11ea-91e6-445141d84e90.PNG)

**git add .**

![git add](https://user-images.githubusercontent.com/62318055/86801968-c0c93900-c09e-11ea-9cd4-fa6eacee5810.PNG)

**git status**

![gti status](https://user-images.githubusercontent.com/62318055/86802004-ca52a100-c09e-11ea-90aa-5d1276313f59.PNG)

**git commit -m "formlogin"**

![git -m](https://user-images.githubusercontent.com/62318055/86801988-c6bf1a00-c09e-11ea-89d0-5015cfa04092.PNG)

 **git remote add origin https://github.com/inanur-ast/Formlogin_1800016023.git**

![git rem](https://user-images.githubusercontent.com/62318055/86802003-c9ba0a80-c09e-11ea-8c3c-86862b782e77.PNG)

**git push -u origin master**

![git push](https://user-images.githubusercontent.com/62318055/86801997-c888dd80-c09e-11ea-898d-1efd34cfc479.PNG)

jika ada keterangan "done" pada langkah ini maka project buku-alamat tersebut sudah ke push digithub dan untuk memastikan apakah sudah ke push atau belum dapat diperiksa pada alamat github.