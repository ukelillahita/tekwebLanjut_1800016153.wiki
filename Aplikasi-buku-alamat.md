1. Pertama kita buat folder dengan perintah angular _ng new buku-alamat_ jika sudah kita tambahkan template material dengan perintah _ng add @angular/material_ lalu pada app.component.html kita isikan seperti dibawah ini
![Screenshot (569)](https://user-images.githubusercontent.com/62324907/79424087-cd7f4900-7fe9-11ea-8dc3-d703fdc5fb0e.png)
2. lalu pada app.component.ts kita isikan seperti ini
![Screenshot (570)](https://user-images.githubusercontent.com/62324907/79424091-ce17df80-7fe9-11ea-90dc-fac7cdbd2b3b.png)
![Screenshot (571)](https://user-images.githubusercontent.com/62324907/79424093-ceb07600-7fe9-11ea-8eea-034a483b22b5.png)
3. app.module.ts
![Screenshot (572)](https://user-images.githubusercontent.com/62324907/79424096-cf490c80-7fe9-11ea-8640-3453ce8c11ca.png)
![Screenshot (573)](https://user-images.githubusercontent.com/62324907/79424101-d07a3980-7fe9-11ea-87a5-66ada704a6c0.png)
4. app.component.css
![Screenshot (574)](https://user-images.githubusercontent.com/62324907/79424104-d1ab6680-7fe9-11ea-8d0b-e3fe554d3204.png)
5. setelah itu kita buat api services dengan perintah _ng g service api_ selanjutnya pada api.service.ts kita isikan seperti dibawah ini
![Screenshot (575)](https://user-images.githubusercontent.com/62324907/79424107-d243fd00-7fe9-11ea-8403-305805d6771f.png)
6. pada xampp\htdocs\rest-api\application\config\database.php kita isikan seperti ini
![Screenshot (576)](https://user-images.githubusercontent.com/62324907/79424110-d243fd00-7fe9-11ea-8238-79f568634079.png)
7. pada xampp\htdocs\rest-api\application\controllers\api.php isikan seperti ini
![Screenshot (577)](https://user-images.githubusercontent.com/62324907/79424047-c5270e00-7fe9-11ea-86d3-baaf4e7297da.png)
8. lalu kita buat database buku_alamat dan tabel alamat untuk kolomnya kita sesuaikan seperti dibawah ini
![Screenshot (578)](https://user-images.githubusercontent.com/62324907/79424049-c6f0d180-7fe9-11ea-8fa2-a393d1c3c76e.png)
9. masukan query seperti dibawah ini dan eksekusi
![Screenshot (579)](https://user-images.githubusercontent.com/62324907/79424052-c7896800-7fe9-11ea-8743-4085ad6e1dbc.png)
10. hasil query yang kita masukan tadi
![Screenshot (580)](https://user-images.githubusercontent.com/62324907/79424056-c821fe80-7fe9-11ea-9b8b-95a7241ac7d2.png)
11. kita buat folder tambah alamat dengan perintah _ng g c tambah-alamat_ lalu pada tambah-alamat.component.html isikan seperti ini
![Screenshot (581)](https://user-images.githubusercontent.com/62324907/79424058-c8ba9500-7fe9-11ea-854f-4e0325f69de8.png)
12. tambah-alamat.component.ts
![Screenshot (582)](https://user-images.githubusercontent.com/62324907/79424061-c9532b80-7fe9-11ea-8bdf-3f0f0c51bf48.png)
13. lalu kita buat juga folder detail-alamat dengan perintah _ng g c detail-alamat_ dan pada detail-alamat.component.html isikan seperti ini
![Screenshot (583)](https://user-images.githubusercontent.com/62324907/79424064-c9ebc200-7fe9-11ea-98a0-b971aad06251.png)
14. detail-alamat.component.ts
![Screenshot (584)](https://user-images.githubusercontent.com/62324907/79424065-c9ebc200-7fe9-11ea-9a2b-411f1dd81b6c.png)
15. kita buat folder dialog-konfirmasi dengan perintah _ng g c dialog-confirmasi_ dan pada dialog-konfirmasi.component.ts kita isikan seperti ini
![Screenshot (585)](https://user-images.githubusercontent.com/62324907/79424067-ca845880-7fe9-11ea-8bca-20018b46c75c.png)
16. dialog-konfirmasi.component.ts
![Screenshot (586)](https://user-images.githubusercontent.com/62324907/79424069-cb1cef00-7fe9-11ea-8a84-d1bb41f23043.png)
17. tahap akhir yaitu mendistribusikan aplikasi dengan cara membuat folder buku-alamat dengan perintah _ng build --base-href_ jika sudah berhasil lalu pindahkan folder buku alamat tadi ke folder xampp/htdocs/
![image](https://user-images.githubusercontent.com/62324907/79426034-c574d880-7fec-11ea-9ec5-13c8cce57c75.png)


dan ini hasil aplikasi saya:
1. Create
![Screenshot (587)](https://user-images.githubusercontent.com/62324907/79424075-cbb58580-7fe9-11ea-9fbe-9fda80930269.png)
2. Read
![Screenshot (588)](https://user-images.githubusercontent.com/62324907/79424079-cc4e1c00-7fe9-11ea-9fe7-928f4f5d58d0.png)
3. Update
![Screenshot (589)](https://user-images.githubusercontent.com/62324907/79424082-cc4e1c00-7fe9-11ea-9cbc-58d808469192.png)
4. Delete
![Screenshot (590)](https://user-images.githubusercontent.com/62324907/79424083-cce6b280-7fe9-11ea-8253-8c28851d4484.png)