Navigasi adalah sebuah mekanisme dan sistem yang mengatur tentang perpindahan halaman yang dilakukan oleh user pada saat event tertentu. Contohnya pada saat user melakukan tap terhadap satu tombol ataupun saat callback selesai(biasannya ditandai dengan loading, ketika loading selesai user akan dipindahkan halaman / load view yang baru). Berbeda dengan browser, pada ionic tidak memiliki “url bar” atau “address bar” sehingga navigasi hanya dilakukan via user input event atau setelah menerima callback tertentu.

Membuat navigasi :

1.Membuat link url pada halaman utama untuk beberaoa konten yang akan diarahkan ke terkait

2.Setting ulang tampilan awal yang ada pada halamanutama.html
Membuat HOME dan Student yang akan dijadikan link urlnya

<img width="540" alt="1" src="https://user-images.githubusercontent.com/62320636/77918079-97418a00-72c5-11ea-8b6e-2fdff6a71efd.PNG">

3.Hasil nya
<img width="960" alt="2" src="https://user-images.githubusercontent.com/62320636/77918187-bc35fd00-72c5-11ea-9659-6ec34f6e5522.PNG">

4.Membuka git bash pada project angular nya di file tekweb1800016013
![3](https://user-images.githubusercontent.com/62320636/77918282-d96acb80-72c5-11ea-8220-e243e436cb66.png)


5.masukan ng generate component pages/home

<img width="457" alt="4" src="https://user-images.githubusercontent.com/62320636/77918463-1fc02a80-72c6-11ea-9774-8db00bb1ade4.PNG">

6.Maka hasilnya kita telah membuat komponen home 

<img width="235" alt="6 1" src="https://user-images.githubusercontent.com/62320636/77921820-73cd0e00-72ca-11ea-83f3-de6849ceb486.PNG">


7.Lalu kita akan megatur routingnya untuk memunculkan dari halaman komponen home
<img width="535" alt="7" src="https://user-images.githubusercontent.com/62320636/77921874-821b2a00-72ca-11ea-9614-d246711332aa.PNG">


8.Hasil setelah routing tadi pada komponen home

<img width="314" alt="8" src="https://user-images.githubusercontent.com/62320636/77921878-82b3c080-72ca-11ea-98cb-e552c1c8aecf.PNG">


9.Lalu untuk membuat pada halaman komponen masing masing yaitu dengan routerlink pada setiap komponen

<img width="458" alt="9" src="https://user-images.githubusercontent.com/62320636/77921885-83e4ed80-72ca-11ea-98c6-0e452b70c041.PNG">

10.Hasil pada  tiap tiap komponen yang sudah di router  pada halamannya masing-masing,yang pada dasarnya sama.

<img width="314" alt="8" src="https://user-images.githubusercontent.com/62320636/77921878-82b3c080-72ca-11ea-98cb-e552c1c8aecf.PNG">





<img width="304" alt="10" src="https://user-images.githubusercontent.com/62320636/77921891-85161a80-72ca-11ea-9bd7-2607a39f7a6a.PNG">



<img width="310" alt="101" src="https://user-images.githubusercontent.com/62320636/77921867-80516680-72ca-11ea-8a51-44666fdeadfe.PNG">

