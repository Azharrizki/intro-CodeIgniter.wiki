## Muhammad azhar rizki / 1800016137 / Tekweb Lanjut B
**Tugas minggu ini :**
* Tambahkan link 'Tambah'  untuk menampilkan form Add Data
* Tambahkan peringatan (alert) "Apakah anda yakin untuk menghapus data?" ketika link Delete di klik seperti pada gambar di attachment 
* Gabungkan dengan form login yang telah anda kerjakan kemarin, setelah login berhasil, akan membuka halaman tampilan daftar user.
 
**Langkah-Langkah**
1. Untuk databasenya kita gunakan database yg minggu lalu.
![image](https://user-images.githubusercontent.com/58629176/87767312-ab919e80-c844-11ea-8311-1125aa42f32a.png)
2. Tambahkan fungsi getUser untuk mengambil data tabel dari database, saveUser untuk menyimpan data dari Modal tambah data, updateUser untuk menyimpan perubahan data dari halaman user_edit.php, deleteUser untuk menghapus data
![Screenshot (85)](https://user-images.githubusercontent.com/58629176/87703769-890c7080-c7c5-11ea-8944-ea114a7cacc4.png)
3. buat controller login dan sesuaikan codingan seperti dibawah
![Screenshot (86)](https://user-images.githubusercontent.com/58629176/87703773-89a50700-c7c5-11ea-94f1-c239290d0c17.png)
4. pada controller user kita tambahkan fungsi add_new, save, edit, updateData, delete dan sesuaikan codinganya 
![Screenshot (87)](https://user-images.githubusercontent.com/58629176/87703708-7a25be00-c7c5-11ea-8d79-9a6b1a43a778.png)
![Screenshot (88)](https://user-images.githubusercontent.com/58629176/87703711-7bef8180-c7c5-11ea-8b99-1bb7fa307b9b.png)
5. pada user_form.php kita isikan code seperti dibawah ini
![Screenshot (89)](https://user-images.githubusercontent.com/58629176/87703714-7c881800-c7c5-11ea-9110-3a20ad4f12b1.png)
6. untuk user_view.php
![Screenshot (90)](https://user-images.githubusercontent.com/58629176/87703720-7eea7200-c7c5-11ea-850f-d7fff90caa07.png)
![Screenshot (91)](https://user-images.githubusercontent.com/58629176/87703731-801b9f00-c7c5-11ea-8759-7729f80efc64.png)
![Screenshot (92)](https://user-images.githubusercontent.com/58629176/87703735-80b43580-c7c5-11ea-9c8e-a8581f20ae3d.png)
![Screenshot (93)](https://user-images.githubusercontent.com/58629176/87703739-81e56280-c7c5-11ea-99a7-9477f00e5daf.png)
7. Untuk user_edit.php, setelah itu kita git bash folder aplikasinya dan masukan perintah _php spark serve_ lalu pada browser kita masuk ke _localhost:8080_
![Screenshot (94)](https://user-images.githubusercontent.com/58629176/87703742-827df900-c7c5-11ea-970d-b4171b402741.png)
***
Hasil codingan diatas : 
* Halaman Login
![Screenshot (77)](https://user-images.githubusercontent.com/58629176/87703747-84e05300-c7c5-11ea-84d5-284781fa8797.png)
* Modal Tambah data
![Screenshot (79)](https://user-images.githubusercontent.com/58629176/87703751-8578e980-c7c5-11ea-88fb-634dc097ab70.png)
* Halaman Utama setelah kita menambahkan data
![Screenshot (80)](https://user-images.githubusercontent.com/58629176/87703754-86118000-c7c5-11ea-9fcb-c38a060b141f.png)
* Halaman Edit data
![Screenshot (81)](https://user-images.githubusercontent.com/58629176/87703757-86aa1680-c7c5-11ea-92a7-336f8ef25f70.png)
* Halaman utama setelah kita mengedit sebuah data
![Screenshot (82)](https://user-images.githubusercontent.com/58629176/87703760-8742ad00-c7c5-11ea-959b-b19eb3e5a56f.png)
* Alert delete data
![Screenshot (83)](https://user-images.githubusercontent.com/58629176/87703762-87db4380-c7c5-11ea-808f-e2d3e87c73d3.png)
* Halaman utama setelah kita hapus salah satu data
![Screenshot (84)](https://user-images.githubusercontent.com/58629176/87703766-8873da00-c7c5-11ea-9530-accc36716987.png)
