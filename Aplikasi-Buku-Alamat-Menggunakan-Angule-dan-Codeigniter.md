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

