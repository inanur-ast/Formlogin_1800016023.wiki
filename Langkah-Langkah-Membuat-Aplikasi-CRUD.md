# Membuat database untuk CRUD pada mysql

1. Membuat table terlebih dahulu dengan menggunakan sqlyog ataupun phpmyadmin. Pada tugas ini saya menggunakan sqlyog, untuk nama database sama dengan database untuk form login hanya menambahkan table untuk user. Nama database : **formlogin** Nama table : **user**

   ![1](https://user-images.githubusercontent.com/62318055/87455713-0d2cef80-c630-11ea-8360-746c2de8fd3b.PNG)

2. Kemudian, menampilkan data dari database dengan membuat file crud.php pada controller.

   **Application/controller/crud.php**

   ![2](https://user-images.githubusercontent.com/62318055/87455714-0dc58600-c630-11ea-81bd-b9accf315583.PNG)  

   Pada bagian **function construct m_data** digunakan untuk memanggil operasi databasenya, untuk bagian **function index** menampilkan data dengan 
   tampil_data() yang telah dibuat dalam model m_data untuk mengambil data dari database kemudian menampilkan ke view v_tampil.

3. Setelah itu, membuat file model dengan nama m_data.php
  
   **application/models/m_data.php**

   ![3](https://user-images.githubusercontent.com/62318055/87455716-0e5e1c80-c630-11ea-9732-bb56bd77d08b.PNG)

   Syntax **return $this->db->get('user');** berfungsi untuk mengambil data dari database, nama table diletakan diparameter get yang kemudian (return) 
   akan mengembalikan pemanggil fungsinya.

4. Selanjutnya, membuat tampilan views dengan nama v_tampil.php.

   **Application/views/v_tampil.php**

   ![4](https://user-images.githubusercontent.com/62318055/87455718-0ef6b300-c630-11ea-8025-e7060fe992c7.PNG)

   ![5](https://user-images.githubusercontent.com/62318055/87455719-0f8f4980-c630-11ea-806d-99459b18df3d.PNG)

   Data hasil query dalam variabel **$user** akan ditampilkan setiap barisnya dengan perintah foreach. Untuk menampilkan data dalam suatu kolom, 
   menggunakan nama kolom dalam tabel di database, sesuaikan penulisan parameter **id, nama, email** dengan database di mysql.

5. Hasil untuk menampilkan data seperti dibawah ini.

   ![tampil](https://user-images.githubusercontent.com/62318055/87455697-09996880-c630-11ea-83c1-6f7ce007a7c0.PNG)

# MEMBUAT TAMBAH DATA

1. Menambahkan function pada file **crud.php** untuk function tambah. Sehingga menjadi seperti ini.
  
   ![6](https://user-images.githubusercontent.com/62318055/87455720-10c07680-c630-11ea-88e9-3994422acc0a.PNG)

   Pada **function tambah()** akan diload ke file v_input.php sehingga saat klik add user akan muncul ke tampilan** v_input.php**

2. Kemudian membuat file views dengan nama v_input untuk membuat form tambah datanya.
  
   **Application/views/v_input.php**

   ![8](https://user-images.githubusercontent.com/62318055/87455725-11f1a380-c630-11ea-9d02-9d24e777d923.PNG)
   
   ![7](https://user-images.githubusercontent.com/62318055/87455723-11590d00-c630-11ea-9bcd-da12da2f41e1.PNG)

   Pada bagian form action akan diarahkan ke method tambah_aksi pada controller crud.php.

3. Setelah itu, menambahkan function pada file crud.php untuk **function tambah_aksi()**, sehingga menjadi seperti ini.
  
    **Application/controller/crud.php**

   ![9](https://user-images.githubusercontent.com/62318055/87455728-1322d080-c630-11ea-8b72-a652c91a93cf.PNG)

    Pada **function tambah_aksi()** tersebut akan menyimpan inputan dari form dengan function **$this->input->post(“nama form input”)** kemudian akan 
    menjadikannya array dan menginput data ke database melalui model m_data. Lalu, akan diredirect ke tempat table tujuan tempat menyimpan data inputan. 
 
4. Selanjutnya, membuat **function input_data** pada models m_data. Sehingga tampilan m_data.php akan seperti ini.
  
   **Application/models/m_data**

   ![10](https://user-images.githubusercontent.com/62318055/87455731-13bb6700-c630-11ea-869d-66236be21945.PNG)

5. Hasil untuk menambahkan data seperti dibawah ini. 

   klik **Add User**.

   ![tampil](https://user-images.githubusercontent.com/62318055/87455697-09996880-c630-11ea-83c1-6f7ce007a7c0.PNG)

   Lalu, menambahkan data ke database -  klik **save**.

   ![adduser2](https://user-images.githubusercontent.com/62318055/87455666-00a89700-c630-11ea-85d1-f8f9e8ca16de.PNG)

   Kemudian, setelah menambahkan data pada tampilan crud data akan bertambah dengan data yang telah kita inputkan tadi, sehingga menjadi seperti dibawah 
   ini.

   ![setelahtambahdata](https://user-images.githubusercontent.com/62318055/87455692-08683b80-c630-11ea-8b3c-06aa17133b32.PNG)

# MENGUPDATE DATA

1. Untuk update data, sudah dibuat link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada **v_tampil.php** di app/Views. 
   Kemudian, membuat method edit pada controller/crud.php sehingga menjadi seperti ini.
  
   **Application/controller/crud.php**

   ![11](https://user-images.githubusercontent.com/62318055/87455733-1453fd80-c630-11ea-88e0-8ce0faa277e1.PNG)

   Pada method edit untuk id sebagai array yang kemudian digunakan untuk mengambil data sesuai **id** dengan menggunakan function **edit_data()** pada 
   model m_data.php kemudian hasil setelah edit akan ditampilkan pada views **v_edit.php**.

2. Kemudian, membuat **function edit_data()** pada model **m_data.php**. Sehingga tampilan m_data.php menjadi seperti ini. 

   ![editdata](https://user-images.githubusercontent.com/62318055/87455685-0605e180-c630-11ea-8869-19124eb81d49.PNG)

3. Setelah itu, membuat views dengan nama v_edit.php.
  **Application/views/v_edit.php**

   ![12](https://user-images.githubusercontent.com/62318055/87455737-161dc100-c630-11ea-9385-6d4eaf4cdcb4.PNG)

   ![13](https://user-images.githubusercontent.com/62318055/87455741-16b65780-c630-11ea-835d-ed921bdb3eb3.PNG)

4. Selanjutnya, membuat fungsi update data. Fungsi edit untuk menampilkan form untuk mengedit data, dan fungsi update untuk mengupdate data dari form ke 
  database. Data yang tadi belum dapat di update karena belum membuat function updata datanya. Untuk membuat **function update** datanya, sekarang 
  tambahkan untuk method update pada controller crud.php.

   **Application/controller/crud.php**

   

   Setelah data diedit kemudian masukkan data yang akan di update kedalam variabel **$data = array** dan variabel **$where** sebagai penentu id mana yang 
   akan di update. Untuk menghandle update data pada database menggunakan function **update_data()** pada model **m_data.php**

5. Selanjutnya, membuat function update_data pada model m_data.php

   **Application/models/m_data.php**

   ![updatedata](https://user-images.githubusercontent.com/62318055/87455699-0aca9580-c630-11ea-972d-9e301d6c4956.PNG)

6. Hasil untuk mengupdate data seperti dibawah ini.

   klik** Edit**.

   ![setelahtambahdata](https://user-images.githubusercontent.com/62318055/87455692-08683b80-c630-11ea-8b3c-06aa17133b32.PNG)

   Lalu, Edit data mana yang akan diubah - klik **Update**.

   ![updatedata1](https://user-images.githubusercontent.com/62318055/87455702-0b632c00-c630-11ea-9113-59198f91fe8e.PNG)

   Kemudian, setelah mengupdate data pada tampilan crud data akan terupdate sesuai dengan data yang telah kita edit tadi, sehingga menjadi seperti 
   dibawah ini.

   ![updatedata2](https://user-images.githubusercontent.com/62318055/87455706-0bfbc280-c630-11ea-9e20-c58400814dc0.PNG)


# MENGHAPUS DATA

1. Untuk delete data, sudah dibuat link untuk memanggil fungsi delete ke masing-masing baris data yang ditampilkan pada **v_tampil.php** di app/Views.

   ![confirmdel](https://user-images.githubusercontent.com/62318055/87455668-01d9c400-c630-11ea-9b33-567074282e3b.PNG)

   Pada link delete untuk membuat peringatan _**(alert) "Apakah anda yakin untuk menghapus data?"**_. Dengan menambahkan script fungsi **konfirmasi()** 
   dengan  menggunakan parameter **id**. Pada link delete apabila saat dipilih _**oke (artinya True)**_ akan memberikan perubahan data pada database yang 
   dipilih akan terhapus, sedangkan apabila _**cancel**_ maka batal untuk menghapus data.

2. Kemudian, membuat method delete pada controller/crud.php sehingga menjadi seperti ini.

   **Application/controller/crud.php**

   ![delete](https://user-images.githubusercontent.com/62318055/87455673-030af100-c630-11ea-8297-8a30c9b944b3.PNG)

   Pada parameter function **delete()** diberikan variabel $id yang berguna untuk menyimpan data id yang dikirim melalui url dari link delete tadi. 
   Kemudian, dikirimkan data array ke model **m_data.php**

3. Kemudian, tambahkan function **delete_data** pada m_data.php sehingga menjadi seperti ini.
   
   **Application/models/m_data.php**

   ![delete1](https://user-images.githubusercontent.com/62318055/87455676-043c1e00-c630-11ea-902e-806829514682.PNG)

   Pada function delete terdapat fungsi** $where** yang digunakan untuk menyeleksi query dan delete untuk menghapus record.

4. Hasil untuk meghapus data seperti dibawah ini.

   Klik **Delete**.

   ![updatedata2](https://user-images.githubusercontent.com/62318055/87455706-0bfbc280-c630-11ea-9e20-c58400814dc0.PNG)

   Kemudian, akan muncul _**alert "Apakah anda yakin untuk menghapus data?"**_, pilih oke atau cancel.

    

   Jika pilih _**Oke**_ data akan terhapus, jika _**cancel**_ maka tetap berada ditampilan crud. 

   ![oke](https://user-images.githubusercontent.com/62318055/87455689-07370e80-c630-11ea-96d9-560cd25a2fa9.PNG)


    Langkah selanjutnya, untuk menggabungkan dengan form login yang telah di kerjakan kemarin, setelah login berhasil, akan membuka halaman tampilan 
    daftar user. Pada controller/login.php setting bagian function **aksi_login** yang sebelumnya saat berhasil login akan diredirect ke halaman home
    **(v_admin.php)** ganti dengan rdirect ke tampilan daftar user **(crud.php)**

    ![aksi](https://user-images.githubusercontent.com/62318055/87505506-37fc5f80-c693-11ea-9034-cb640926040c.PNG)

     saat login username dan password yang digunakan adalah database yang telah dibuat pada mysql tugas form login sebelumnya. apabila username dan 
     password salah tidak bisa masuk ke halaman tampilan daftar user apabila berhasil maka login akan di redirect ke halaman tampilan daftar user
     
     ![log](https://user-images.githubusercontent.com/62318055/87506272-19976380-c695-11ea-93f8-f8f837445152.PNG)

     Hasil tampilan setelah berhasil login akan di redirect ke halaman tampilan daftar user.

     ![tampil](https://user-images.githubusercontent.com/62318055/87506276-1bf9bd80-c695-11ea-91bb-7dc551154a0d.PNG)

### PUSH TUGAS MEMBUAT APLIKASI CRUD (TAMPILAN DAFTAR USER) KE GITHUB

    Dengan perintah :
    1. git init
    2. git add . 
    3. git commit -m "aplikasi_crud"
    4. git remote add origin https://github.com/inanur-ast/Formlogin_1800016023.git
    5. git push -u origin master
    6. git remote add origin https://github.com/inanur-ast/Formlogin_1800016023.git


![git](https://user-images.githubusercontent.com/62318055/87506751-45671900-c696-11ea-8dd5-4ce49f04d1d1.PNG)
