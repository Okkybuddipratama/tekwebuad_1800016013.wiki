1.Membuka Website angular pada angular.io untuk installasi karna ada panduannya dalam berbahasa inggris
![1](https://user-images.githubusercontent.com/62320636/77310122-5af3b400-6d30-11ea-8dbf-5b048bd78f5b.png)

2.Lalu melakukan instalasi di cmd 
![2](https://user-images.githubusercontent.com/62320636/77310145-6ba42a00-6d30-11ea-9780-fc1656e57a1c.png)

3.ketik npm install –g @angular/cli pada cmd untuk proses instalasi
<img width="675" alt="a2" src="https://user-images.githubusercontent.com/62320636/77310224-8d051600-6d30-11ea-8e4a-7da1d4ff5b55.PNG">

4.Jika selesai akan terlihat seperti ini untuk hasil proses instalasi nya
<img width="676" alt="a3" src="https://user-images.githubusercontent.com/62320636/77310254-9a220500-6d30-11ea-9f51-ef72760f3ce9.PNG">

5.Untuk memastikan angular sudah terinsal silahkan cek pada ng –version 
Disini saya memakai angluar cli versi 9.0.7
<img width="672" alt="a5" src="https://user-images.githubusercontent.com/62320636/77310310-b32ab600-6d30-11ea-89fa-efe6323362da.PNG">

6.Selanjutnya adalah membuat project baru dengan nama ng new tekweb[nim] 
<img width="673" alt="ang2" src="https://user-images.githubusercontent.com/62320636/77310347-c2116880-6d30-11ea-80f6-dafa984b93cc.PNG">

7.Proses instalasi sistem akan mengambil file-file dalam project untuk membangun web menggunakan angular dan proses berhasil instalasi
<img width="960" alt="ang4" src="https://user-images.githubusercontent.com/62320636/77316127-64364e00-6d3b-11ea-903b-8e272048a6f2.PNG">

8.lalu masuk pada folder tekweb1800016013 yang sudah kita buat 
Node_modules :file file hanya untuk developing
Src :file-file yang akan kita akan gunakan 
![3](https://user-images.githubusercontent.com/62320636/77316206-89c35780-6d3b-11ea-8d8d-ed4ada457eef.png)

9.lalu masuk kedalamproject  dengan cd tekweb1800016013 dan untuk menjalankan aplikasinya untuk membagun server otomatis dengan ng serve 

<img width="679" alt="ang5" src="https://user-images.githubusercontent.com/62320636/77316520-24bc3180-6d3c-11ea-9973-d6fe67a17410.PNG">

10.hasil dari proses instalasi dari servernya dan tidak boleh ditutup untuk mengakses aplikasinya dengan open your browser localhost:4200

<img width="673" alt="ang6" src="https://user-images.githubusercontent.com/62320636/77316551-31d92080-6d3c-11ea-8c89-adf5bde429f5.PNG">

11.maka hasilnya terlihat seperti ini dan dapat dijalankan
![4](https://user-images.githubusercontent.com/62320636/77316585-41586980-6d3c-11ea-9e36-b0964b8c3b26.png)

12.lalu kita akan memanipulasi konten stuktur filenya,nah masuk kedalam folder src lalu ke folder app
Folder src ini adalah file inti pada web yaitu index.html
![5](https://user-images.githubusercontent.com/62320636/77316618-5208df80-6d3c-11ea-8cdc-4412cf143efa.png)


13.Buatlah file baru dengan nama "halaman-utama.html" yang berisi:
<h1> Nama Mahasiswa </h1>
<h3>NIM</h3>
<ul>
<li><a>Praktikum 3</a></li>
<li><a>Praktikum 4</a></li>
..
[sampai dengan praktikum 10]
<ul>

![7](https://user-images.githubusercontent.com/62320636/77316669-6a78fa00-6d3c-11ea-9a0b-15bd975dfa42.png)

14.Lalu save didalam file src> app
![8](https://user-images.githubusercontent.com/62320636/77316725-841a4180-6d3c-11ea-8821-fefe69fbce81.png)

15.lalu membuka file di app didalam sini adalah file penting tempat pemanggilan class,selanjutnya kita membuka app.componet.tss  yang dimana kita akan mengubah atau memanipulasi 
![9](https://user-images.githubusercontent.com/62320636/77316779-98f6d500-6d3c-11ea-8d77-ed7a48ebd53d.png)

16.lalu ubah pada baris ke-5 kita panggil file yang sudah kita buat tadi yaitu halaman-utama.html
![10](https://user-images.githubusercontent.com/62320636/77316812-a57b2d80-6d3c-11ea-92de-520e8506913c.png)

17.contohnya adalah seperti ini untuk pemanggilan 
![11](https://user-images.githubusercontent.com/62320636/77316843-b5930d00-6d3c-11ea-9c80-841e6985c0af.png)

18.hasilnya setelah dilakukan pemanggilan yang sudah kita ubah
![12](https://user-images.githubusercontent.com/62320636/77316854-b88dfd80-6d3c-11ea-9191-1a65514bd521.png)



