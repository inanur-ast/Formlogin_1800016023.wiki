# Membuat database untuk CRUD pada mysql

1. Membuat table terlebih dahulu dengan menggunakan sqlyog ataupun phpmyadmin. Pada tugas ini saya menggunakan sqlyog, untuk nama database sama dengan database untuk form login hanya menambahkan table untuk user. Nama database : **formlogin** Nama table : **user**


2. Kemudian, menampilkan data dari database dengan membuat file crud.php pada controller.

   **Application/controller/crud.php**

   Pada bagian **function construct m_data** digunakan untuk memanggil operasi databasenya, untuk bagian **function index** menampilkan data dengan 
   tampil_data() yang telah dibuat dalam model m_data untuk mengambil data dari database kemudian menampilkan ke view v_tampil.

3. Setelah itu, membuat file model dengan nama m_data.php
  
   **application/models/m_data.php**

   Syntax **return $this->db->get('user');** berfungsi untuk mengambil data dari database, nama table diletakan diparameter get yang kemudian (return) 
   akan mengembalikan pemanggil fungsinya.

4. Selanjutnya, membuat tampilan views dengan nama v_tampil.php.

   **Application/views/v_tampil.php**

   Data hasil query dalam variabel **$user** akan ditampilkan setiap barisnya dengan perintah foreach. Untuk menampilkan data dalam suatu kolom, 
   menggunakan nama kolom dalam tabel di database, sesuaikan penulisan parameter **id, nama, email** dengan database di mysql.

5. Hasil untuk menampilkan data seperti dibawah ini.


# MEMBUAT TAMBAH DATA

1. Menambahkan function pada file **crud.php** untuk function tambah. Sehingga menjadi seperti ini.

   Pada **function tambah()** akan diload ke file v_input.php sehingga saat klik add user akan muncul ke tampilan** v_input.php**

2. Kemudian membuat file views dengan nama v_input untuk membuat form tambah datanya.
  
   **Application/views/v_input.php**
   

   Pada bagian form action akan diarahkan ke method tambah_aksi pada controller crud.php.

3. Setelah itu, menambahkan function pada file crud.php untuk **function tambah_aksi()**, sehingga menjadi seperti ini.
  
    **Application/controller/crud.php**

    Pada **function tambah_aksi()** tersebut akan menyimpan inputan dari form dengan function **$this->input->post(“nama form input”)** kemudian akan 
    menjadikannya array dan menginput data ke database melalui model m_data. Lalu, akan diredirect ke tempat table tujuan tempat menyimpan data inputan. 
 
4. Selanjutnya, membuat **function input_data** pada models m_data. Sehingga tampilan m_data.php akan seperti ini.
  
   **Application/models/m_data**

5. Hasil untuk menambahkan data seperti dibawah ini. 

   klik **Add User**.

   Lalu, menambahkan data ke database -  klik **save**


   Kemudian, setelah menambahkan data pada tampilan crud data akan bertambah dengan data yang telah kita inputkan tadi, sehingga menjadi seperti dibawah 
   ini.

# MENGUPDATE DATA

1. Untuk update data, sudah dibuat link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada **v_tampil.php** di app/Views. 
   Kemudian, membuat method edit pada controller/crud.php sehingga menjadi seperti ini.
  
   **Application/controller/crud.php**

   Pada method edit untuk id sebagai array yang kemudian digunakan untuk mengambil data sesuai **id** dengan menggunakan function **edit_data()** pada 
   model m_data.php kemudian hasil setelah edit akan ditampilkan pada views **v_edit.php**.

2. Kemudian, membuat **function edit_data()** pada model **m_data.php**. Sehingga tampilan m_data.php menjadi seperti ini. 

3. Setelah itu, membuat views dengan nama v_edit.php.
  **Application/views/v_edit.php**



4. Selanjutnya, membuat fungsi update data. Fungsi edit untuk menampilkan form untuk mengedit data, dan fungsi update untuk mengupdate data dari form ke 
  database. Data yang tadi belum dapat di update karena belum membuat function updata datanya. Untuk membuat **function update** datanya, sekarang 
  tambahkan untuk method update pada controller crud.php.

   **Application/controller/crud.php**

   Setelah data diedit kemudian masukkan data yang akan di update kedalam variabel **$data = array** dan variabel **$where** sebagai penentu id mana yang 
   akan di update. Untuk menghandle update data pada database menggunakan function **update_data()** pada model **m_data.php**

5. Selanjutnya, membuat function update_data pada model m_data.php

   **Application/models/m_data.php**



6. Hasil untuk mengupdate data seperti dibawah ini.

   klik** Edit**.

   Lalu, Edit data mana yang akan diubah - klik **Update**



   Kemudian, setelah mengupdate data pada tampilan crud data akan terupdate sesuai dengan data yang telah kita edit tadi, sehingga menjadi seperti 
   dibawah ini.


# MENGHAPUS DATA

1. Untuk delete data, sudah dibuat link untuk memanggil fungsi delete ke masing-masing baris data yang ditampilkan pada **v_tampil.php** di app/Views.

   Pada link delete untuk membuat peringatan _**(alert) "Apakah anda yakin untuk menghapus data?"**_. Dengan menambahkan script fungsi **konfirmasi()** 
   dengan  menggunakan parameter **id**. Pada link delete apabila saat dipilih _**oke (artinya True)**_ akan memberikan perubahan data pada database yang 
   dipilih akan terhapus, sedangkan apabila _**cancel**_ maka batal untuk menghapus data.

2. Kemudian, membuat method delete pada controller/crud.php sehingga menjadi seperti ini.

   **Application/controller/crud.php**

   Pada parameter function **delete()** diberikan variabel $id yang berguna untuk menyimpan data id yang dikirim melalui url dari link delete tadi. 
   Kemudian, dikirimkan data array ke model **m_data.php**

3. Kemudian, tambahkan function **delete_data** pada m_data.php sehingga menjadi seperti ini.
   
   **Application/models/m_data.php**


   Pada function delete terdapat fungsi** $where** yang digunakan untuk menyeleksi query dan delete untuk menghapus record.

4. Hasil untuk meghapus data seperti dibawah ini.

   Klik **Delete**

   Kemudian, akan muncul _**alert "Apakah anda yakin untuk menghapus data?"**_, pilih oke atau cancel. 

   Jika pilih _**Oke**_ data akan terhapus, jika _**cancel**_ maka tetap berada ditampilan crud. 




***

***
