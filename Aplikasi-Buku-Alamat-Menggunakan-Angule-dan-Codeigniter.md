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
2. Setelah itu agar aplikasi angular dapat terhubung dengan API Codeigniter pasang modul HTTP
pada app.module.ts.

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
13. Ubah app.component.html menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79777843-0f015280-8362-11ea-82f4-6befd072ce58.png)
14. Tambahkan fungsi simpan(data) pada api.service.ts
![image](https://user-images.githubusercontent.com/62327341/79777912-250f1300-8362-11ea-96fd-84a825187a31.png)
15. Import dan tambahkan kode pada file tambah-alamat.component.ts
![image](https://user-images.githubusercontent.com/62327341/79777993-4112b480-8362-11ea-92f8-976ac8f6d907.png)
16. Import dan tambahkan kode pada file tambah-alamat.component.ts
![image](https://user-images.githubusercontent.com/62327341/79778037-55ef4800-8362-11ea-9677-58a452fbd034.png)
17. Modifikasi tambah-alamat.component.html menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79778104-6dc6cc00-8362-11ea-890c-c6f4ecb34089.png)
18. Import dan modifikasi file menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79778168-88994080-8362-11ea-8f9c-e7a73b4519a9.png)
19. Pada app.component.ts ubah fungsi buatAlamat(). This.dialogRef.close(true); ubah menjadi this.getData();
![image](https://user-images.githubusercontent.com/62327341/79778240-a4044b80-8362-11ea-8874-eb2d0b70317c.png)
20. Modifikasi file app.component.html untuk manampilkan detail data yang tersimpan.
![image](https://user-images.githubusercontent.com/62327341/79778342-cac28200-8362-11ea-8608-96a5b6305d68.png)
21. Tambahkan kode data:item pada fungsi detailAlamat(item) di file app.component.ts
![image](https://user-images.githubusercontent.com/62327341/79778405-e2016f80-8362-11ea-8e90-55f15e4ff008.png)
22. Pada detail-alamat.component.ts  tambahkan kode menjadi seperti berikut
![image](https://user-images.githubusercontent.com/62327341/79778464-f7769980-8362-11ea-943a-42fd8e8d8685.png)
23. Tambahkan kode pada detail-alamat.component.html menjadi seperti berikut
![image](https://user-images.githubusercontent.com/62327341/79778529-0b220000-8363-11ea-8ef5-01975c150991.png)
24. Tambahkan fungsi editAlamat(data) pada app.component.ts menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79778570-21c85700-8363-11ea-8cb0-9c3bcd8ba7b6.png)
25. Modifikasi tambah-alamat.component.ts menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79778688-5d632100-8363-11ea-951b-6ce544dd0089.png)
26. Tambahkan kode pada fungsi buatAlamat() pada app.component.ts menjadi seperti berikut.
![image](https://user-images.githubusercontent.com/62327341/79778773-7c61b300-8363-11ea-85e6-65b615d2e850.png)
27.  Tambahkan kode pada app.component.ts seperti berikut. 
![image](https://user-images.githubusercontent.com/62327341/79778832-926f7380-8363-11ea-8219-9c5491a48bc2.png)
28. Pastikan pada button delete telah ditambah parameter id.
![image](https://user-images.githubusercontent.com/62327341/79778881-a4e9ad00-8363-11ea-945f-b117eea19b53.png)
29. Pada api.service.ts tambahkan fungsi seperti gambar berikut.
![image](https://user-images.githubusercontent.com/62327341/79778959-c2b71200-8363-11ea-9712-106d1cc0942a.png)
30. Langkah terakhir adalah mendistribusikan aplikasi ke website. Jalankan perintah ng build –base-href ./ pada cmd . kemudian pindahkan folder dist/buku-alamat ke dalam folder htdocs di xampp. Pastikan nama folder adalah buku-alamat. 
![image](https://user-images.githubusercontent.com/62327341/79779018-d5c9e200-8363-11ea-9358-220856674d20.png)
31. Kemudian buka pada browser anda localhost/buku-alamat.
![image](https://user-images.githubusercontent.com/62327341/79779101-fd20af00-8363-11ea-9fad-d7006d32af50.png)


                                             ### SEKIAN DAN TERIMAKASIH