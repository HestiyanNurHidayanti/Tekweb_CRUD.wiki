Sebelumya kita sudah membuat form login dengan CI 4, sekarang kita akan membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Menggunakan database yang sebelumnya sudah dibuat di tutorial form login. Untuk tampilan dari halaman user akan ada tombol untuk tambah data, edit, delete, dan logout, lalu apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus. 

## Langkah-langkahnya seperti berikut:

1. Membuat fungsi untuk menampilkan data yang ada di database. Buka model M_user kemudian tambahkan fungsi get_user berikut. 
![image](https://user-images.githubusercontent.com/62326991/87845935-341c4780-c8f6-11ea-8963-2c9b19d5f9a7.png)

2. Membuat controller untuk menampilkan viewnya, buat dengan nama User, kemudian tambahkan kode : 
![image](https://user-images.githubusercontent.com/62326991/87845950-5c0bab00-c8f6-11ea-8895-baa272a024d9.png)

Kode tersebut berfungsi untuk menampilkan data yang sudah dibuat di database ke dalam view user_view yang akan dibuat. Bisa juga membawa data ke dalam view tersebut dengan memasukkan parameter $data, kemudian user akan menjadi variabel baru atau data baru yang bisa kita tambahkan di dalam view tersebut.

3. Membuat halaman user view, membuat halaman untuk menampilkan datanya, di folder Views buat file dengan nama user_view kemudian tambahkan kode : 
![image](https://user-images.githubusercontent.com/62326991/87845980-a3923700-c8f6-11ea-88af-5ef19af2bff7.png)
![image](https://user-images.githubusercontent.com/62326991/87846428-ebff2400-c8f9-11ea-93b5-a359ac67cadb.png)

Gunakan html untuk membuat viewnya. Pada kode diatas menggunakan framework bootstrap untuk menyusun halaman tersebut supaya lebih rapi. Lalu sudah menambahkan tombol / button tambah data, edit, delete, dan juga logout. Kemudian bisa juga menambahkan fungsi pada kode javascriptnya untuk memunculkan dialog konfirmasi apabila tombol hapus di klik.

Bila di perhatikan pada button tambah data terdapat href="/user/tambahdata" yang artinya apabila tombol tersebut di klik, maka akan mengarah pada controller user kemudian memanggil fungsi tambahdata. Fungsi tambah data akan dibuat juga nantinya

Kemudian dibagian button edit ada atribut href="/user/edit/= $row['user_id']; ?>" yang artinya ketikan button edit di klik akan mengarah ke controller user dan memanggil fungsi edit dengan mambawa parameter id sesuai dengan data yang dipilih.
![image](https://user-images.githubusercontent.com/62326991/87846173-06d09900-c8f8-11ea-972d-498a66166e9d.png)

Pada kode dibawah, terdapat fungsi hapus Data dengan parameter id yang akan dikirm ke dalam button delete. Jika button delete di klik maka akan muncul dialog konfirmasi, jika OK di klik maka akan mengarah ke controller user method delete dan membawa parameter id sesuai data yang di pilih. Kemudian di atribut buttonnya di tambahkan onclick="hapusData(= $row['user_id']; ?>)" untuk memanggil fungsi yang ada pada javascript tersebut. 

4. Membuat halaman tambah data Sama seperti sebelumnya kita akan membuat view untuk menampilkan form tambah data, kita juga menggunakan bootstrap disini. Tambahkan kode berikut ini.
![image](https://user-images.githubusercontent.com/62326991/87846296-156b8000-c8f9-11ea-893e-c1ac25a17fb2.png)
![image](https://user-images.githubusercontent.com/62326991/87846300-1ac8ca80-c8f9-11ea-9c2d-af6026261cd9.png)

Bila diperhatikan atribut formnya yaitu action="/user/save" method="POST" artinya ketika tombol save di klik maka akan diarahkan dengan controller user dan memanggil fungsi save yang akan dibuat nanti dan juga menggunakan method POST untuk mengirim data. 

5. Membuat halaman edit data sama seperti sebelumnya yang dibuat file di dalam folder Views untuk menampilkan view edit data, tambahkan kode: 
![image](https://user-images.githubusercontent.com/62326991/87846349-69766480-c8f9-11ea-8706-2a75bf6873b5.png)
![image](https://user-images.githubusercontent.com/62326991/87846378-9e82b700-c8f9-11ea-9a71-8746116df9b5.png)

Terdapat atribut action="/user/updateData" method="POST" pada formnya yang mengarah ke controller user dan fungsi updateData yang akan kita buat, lalu untuk mengirim data kembali kita menggunakan method POST. 

6. Membuat fungsi untuk menambah data pada model Sekarang kita buka model yang sudah kita buat tadi yaitu M_user, kemudian disini kita akan membuat fungsi saveUser untuk menyimpan data user. Kita menggunakan query builder CI 4 seperti berikut, tambahkan kode ini.
![image](https://user-images.githubusercontent.com/62326991/87846481-692a9900-c8fa-11ea-9eca-5b2098a8e8b5.png)
Artinya insert into table user dengan membawa parameter data yang akan di dapatkan dari controller nantinya. 

7. Membuat fungsi untuk menghapus data pada model Masih di dalam model M_user tambahkan fungsi untuk menghapus data berikut.
![image](https://user-images.githubusercontent.com/62326991/87846486-78a9e200-c8fa-11ea-8f39-7d144d76de8e.png)

8. Membuat fungsi untuk update data pada model Kemudian tambahkan satu fungsi lagi di M_user untuk melakukan update data.
![image](https://user-images.githubusercontent.com/62326991/87846523-bad32380-c8fa-11ea-8259-1f0d3e0adca6.png)

9. Membuat fungsi tambah data di controller user Oke sekarang masuk ke dalam controller User kemudian tambahkan fungsi berikut: 
![image](https://user-images.githubusercontent.com/62326991/87846533-ca526c80-c8fa-11ea-8e84-b7af7334788a.png)
ada fungsi diatas kita arahkan dulu ke halaman view tambah data, kemudian apabila tombol save di klik, maka akan mengambil inputan dari form dan memanggil fungsi saveUser untuk menyimpan datanya ke database lalu di redirect lagi ke halaman user untuk menampilkan data tersebut.

10. Membuat fungsi delete Masih di dalam controller, kita buat fungsi delete untuk menghapus data apabila tombol delete di klik pada halaman user yang tadi sudah kita arahkan ke method delete ini.
![image](https://user-images.githubusercontent.com/62326991/87846548-df2f0000-c8fa-11ea-9c18-370dcc2ac648.png)

11. Membuat fungsi edit dan update data Kemudian kita buat fungsi lagi di dalam controller user untuk edit dan hapus data, tambahkan kode berikut.
![image](https://user-images.githubusercontent.com/62326991/87846559-f372fd00-c8fa-11ea-8cf1-adad2604be1c.png)
Ketika tombol edit di klik pada halaman user maka akan mengarah ke halaman edit user dengan membawa parameter id, kemudian setelah data di update akan redirect kembali ke halaman user untuk menampilkan data.

12. Redirect dari login ke user Terakhir kita akan redirect ke halaman user apabila berhasil login. Pada artikel sebelumnya yang sudah kita buat yaitu tentang login form, kita hanya tinggal mengganti viewnya saja ketika login berhasil.
![image](https://user-images.githubusercontent.com/62326991/87846574-08e82700-c8fb-11ea-80ea-93031f64555a.png)
Kita bisa menggunakan kode diatas untuk masuk ke halaman user apabila berhasil login. 

13. Hasil Berikut tampilan atau hasil akhir dari kodingan diatas.

Login lalu masukkan email dan password, dan menampilkan data login, lalu akan muncul hasil seperti ini:
![image](https://user-images.githubusercontent.com/62326991/87846746-5add7c80-c8fc-11ea-9596-6fb81a5d524f.png)

Ketika tombol tambah data di klik, akan mengarah ke halaman untuk menambah data user:
![image](https://user-images.githubusercontent.com/62326991/87846758-75aff100-c8fc-11ea-9606-294e5089558e.png)

Menampilkan dialog konfirmasi ketika tombol delete di klik untuk menghapus data:
![image](https://user-images.githubusercontent.com/62326991/87846791-b90a5f80-c8fc-11ea-94d2-958cb0d3aea1.png)

Menampilkan tombol simpan data ketika sedang mengedit data: 
![image](https://user-images.githubusercontent.com/62326991/87846769-88c2c100-c8fc-11ea-9bb2-7d62eb289b5a.png)

### TERIMA KASIH







