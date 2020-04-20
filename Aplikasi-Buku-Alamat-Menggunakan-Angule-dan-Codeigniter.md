Berikut Langkah-Langkah Membuat Aplikasi Buku Alamat Menggunakan Angular dan Codeigniter.

1. Project1 membuat aplikasi buku alamat dengan fungsional CRUD (Create, Read, Update, Delete).ok langsung sja kita buat seperti contoh dibawah.
![image](https://user-images.githubusercontent.com/62327341/79768931-a6ac7400-8355-11ea-8064-b2a370342152.png)
2.Dan kita masuk ke Folder yang telash kita buat yaiut Buku-Alamat setelah itu langsung kita cek servernya dengan cara ng serve. berikut contohnya.
![01](https://user-images.githubusercontent.com/62327341/79769989-fdff1400-8356-11ea-8c31-4fc9c0d7833a.png)
3. Selanjutnya kita integrasikan material desain kedalam projek angular kita dengan perintah ng add @angular/material.
![02](https://user-images.githubusercontent.com/62327341/79770316-72d24e00-8357-11ea-81ab-f6a61b15ef29.png)
4. Kemudian di app.module.ts berisi seperti ini.
![03](https://user-images.githubusercontent.com/62327341/79770790-13287280-8358-11ea-90e9-3177bcb1abcf.png)
5. setelah itu kita Isi app.component.html seperti ini
![image](https://user-images.githubusercontent.com/62327341/79771087-7dd9ae00-8358-11ea-93a6-9ffcf5eafdff.png)
6. dan kita beri CSS di app.component.css.
![image](https://user-images.githubusercontent.com/62327341/79771208-aa8dc580-8358-11ea-9810-c5997780903c.png)
7. Selanjutnya kita membuat desain/commponent baru yang bernama dialog tambah alamat, kita gunakan perintah ng generate component tambah-alamat, pasikan sudah masuk dalam folder buku-alamat.
![04](https://user-images.githubusercontent.com/62327341/79772158-f2f9b300-8359-11ea-8e97-0a908ea252a9.png)
8. selanjutnya kita lihat app.component.ts pastikan tambah alamat component sudah teimport seperti ini
![image](https://user-images.githubusercontent.com/62327341/79772608-79ae9000-835a-11ea-852e-045b2e1df212.png)
9. Buat komponen detail-alamat. Caranya sama seperti membuat komponen tambah-alamat dengan perintah ng generate component detail-alamat.
![image](https://user-images.githubusercontent.com/62327341/79772750-a793d480-835a-11ea-8f42-c1fc00304ea5.png)
10. Kemudian pada detail-alamat.component.html tambahkan kode berikut.
![04](https://user-images.githubusercontent.com/62327341/79773097-3274cf00-835b-11ea-92e1-7af81ba454d5.png)
11. Selanjutnya kita tambahkan kode detail alamat commponent di app.module.ts  seperti di bawha ini bro.
![image](https://user-images.githubusercontent.com/62327341/79773475-b4fd8e80-835b-11ea-8d9d-ccf187bf52b7.png)
12. Kita Import komponen detail-alamat pada app.component.ts dan tambahkan fungsi detailAlamat() seperti gambar dibawah ok.
![image](https://user-images.githubusercontent.com/62327341/79773574-d2caf380-835b-11ea-92c8-d82309210958.png)
13. Pada app.component.html tambahkan kode untuk memanggil fungsi detailAlamat() di list-menu.
![image](https://user-images.githubusercontent.com/62327341/79773768-10c81780-835c-11ea-981e-4ef072adb27b.png)
14. Selanjutnya kita Buat komponen baru yaitu dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi (ini adalah shortcut sebagai tanda hasilnya berhasil).
![image](https://user-images.githubusercontent.com/62327341/79773964-55ec4980-835c-11ea-9c85-b51ba3732c66.png)
15. Masukkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts
![image](https://user-images.githubusercontent.com/62327341/79774091-892ed880-835c-11ea-81bc-5fb251dc8691.png)
16. lalu kita tambahkan fungsi konfirmasiHapus() pada app.component.ts dan jangan lupa import komponen DialogKonfirmasiComponent.
![image](https://user-images.githubusercontent.com/62327341/79774212-b4192c80-835c-11ea-99d5-f379cdef6e92.png)
17. Kita tambahkan kode pada file dialog-konfirmasi.component.html menjadi seperti ini ok.
![image](https://user-images.githubusercontent.com/62327341/79774354-e3c83480-835c-11ea-9497-236a910d3fd9.png)

Sekrang kita akan membuat Dialog Edit Data ya ok.
1. Untuk membuat dialog edit data Membutuhkan tersedianya server untuk penyimpanan data. Untuk menghubungkan antara aplikasi angular dengan server kita akan menggunakan PHP. Sebagai media perantaranya kita menggunakan API. Jangan lupa untuk mengaktifkan xampp. Langkah pertama adalah install Codeigniter(framework php) setelah terdownload taruh folder pada htdocs xampp. 
2. Setelah itu agar aplikasi angular dapat terhubung dengan API Codeigniter pasang modul HTTP pada app.module.ts
![image](https://user-images.githubusercontent.com/62327341/79776090-66ea8a00-835f-11ea-9a42-4de558588f91.png)
3. Lalu pada cmd ketikkan perintah ng g service api untuk membuat api.service.ts
![image](https://user-images.githubusercontent.com/62327341/79776166-85e91c00-835f-11ea-95f5-91ba79888335.png)
4. Pada file api.service.ts ketikkan kode seperti berikut
![image](https://user-images.githubusercontent.com/62327341/79776214-9dc0a000-835f-11ea-8be2-0f84e34597a4.png)
5. Untuk memanggil data pada server tambahkan kode pada file app.component.ts
![image](https://user-images.githubusercontent.com/62327341/79776257-add87f80-835f-11ea-88db-8df2c0a56c6d.png)
6. Nyalakan apache dan mysql pada xampp. Buka localhost pada browser. Buka console pada network status. Jika statusnya “OK” seperti gambar dibawah maka permintaan data dari aplikasi angular sudah berjalandan memperoleh respon dari server. 
![image](https://user-images.githubusercontent.com/62327341/79776341-cf396b80-835f-11ea-8370-3c6ee878ffe6.png)
7. Kemudian buat database dengan nama buku_alamat di sini saya menggunakan mySQL langsung saja kita buat dengan nama table alamat sebagai berikut.
![04](https://user-images.githubusercontent.com/62327341/79776693-4bcc4a00-8360-11ea-87e0-8e0dbb4c4118.png)
8. Lalu kita isi tabel database seperti contoh di bawah ini.
![04](https://user-images.githubusercontent.com/62327341/79777097-f04e8c00-8360-11ea-98a2-fa56c78081d8.png)
9. Langkah selanjutnya adala pada folder rest-api/application/config/database.php isikan buku_alamat (nama database yang telah kita buat) pada atribut database. 
![image](https://user-images.githubusercontent.com/62327341/79777201-1c6a0d00-8361-11ea-85a7-f019becbcd90.png)
10. Pada api.service.ts tambahkan kode menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79777377-5a673100-8361-11ea-88d9-78637192e7ad.png)
11. Ubah fungsi getData() pada file app.component.ts menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79777541-98645500-8361-11ea-9626-bf6c13c97747.png)
12. Periksa apakah data alamat yang disediakan oleh API Codeigniter telah tersedia dengan membuat console network pada browser lihat pada data
![image](https://user-images.githubusercontent.com/62327341/79777654-c3e73f80-8361-11ea-801c-f543e0ed0f40.png)







