Welcome to the tekwebuad_1800016013 wiki!



_1.Ulasan Mengenai Node.js_



**Node.js**
Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript. Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.
Untuk mengeksekusi Javascript sebagai bahasa server diperlukan engine yang cepat dan mempunyai performansi yang bagus. Engine Javascript dari Google bernama V8-lah yang dipakai oleh Node.js yang juga merupakan engine yang dipakai oleh browser Google Chrome.

**Bagaimana Node.js Bekerja?**
Berbeda dengan bahasa pemrograman sisi server pada umumnya yang bersifat blocking, Node.js bersifat non-blocking, sebagaimana halnya JavaScript bekerja. Node.js berjalan dengan basis event (event-driven). Maksud dari Blocking secara sederhana adalah, bahwa suatu kode program akan dijalankan hingga selesai, baru kemudian beralih ke kode program selanjutnya.
Misalkan kita memiliki program dengan algoritma berikut:
1.Terima rekues untuk halaman blog
2.ambil data blog dari database
3.tulis html berisi data blog
4.kirim respon ke klien
Bila kita menggunakan bahasa pemrograman blocking yang bersifat multi-thread, pada poin kedua saat program mengambil data dari database selama jangka waktu tertentu pada satu thread, maka thread lain yang disiapkan untuk menjalankan poin ketiga (yakni menulis data dari database ke dalam bentuk HTML) tidak akan dijalankan hingga thread untuk poin kedua mengembalikan data. Ini sebenarnya bukan masalah karena CPU menjalankan proses dengan sangat cepat. Hanya saja, Node.js dengan single-threaded-nya melakukan dengan cara yang berbeda.
Node.js, alih-alih mengalokasikan thread untuk setiap poin, dia hanya akan membuat thread hanya apabila ada event yang membutuhkan hal tersebut. Contohnya untuk kasus di atas, ketika program mengambil data dari database, program hanya akan membuat thread atau dengan kata lain mulai memproses poin ketiga hanya apabila data dari database sudah diterima, menggunakan callback. Selain itu, bila ada proses lain yang tidak tergantung pada data tadi, maka proses tersebut akan dijalankan tanpa harus menunggu pengambilan data selesai.

**Kelebihan Memakai Node.js**
Node.js menggunakan bahasa pemrograman JavaScript yang diklaim sebagai bahasa pemrograman yang paling populer dan banyak dikenal oleh masyarakat luas
Node.js mampu menangani ribuan koneksi bersamaan dengan penggunaan resource minimum untuk setiap prosesnya
Node.js sangat diandalkan terutama untuk membuat aplikasi real-time
Node.js adalah project open source, sehingga siapapun dapat melihat struktur kode dan juga dapat berkontribusi untuk pengembangannya
Penggunaan JavaScript di sisi server dan juga client meminimalisir ketidakcocokan antar dua sisi lingkungan pemrograman, seperti terkait komunikasi data yang mana menggunakan struktur JSON yang sama di kedua sisi, validasi form yang sama yang dapat dijalankan di sisi server dan client, dan sebagainya.
Database NoSQL seperti MongoDB dan CouchDB mendukung langsung Javascript sehingga interfacing dengan database ini akan jauh lebih mudah.
Node.js memakai V8 yang selalu mengikuti perkembangan standar ECMAScript (nama standar resmi dari JavaScript, Namun JavaScript yang lebih dikenal dalam implementasinya), sehingga tidak perlu ada kekhawatiran bahwa browser tidak mendukung fitur-fitur di Node.js.




_2.Ekosistem sistem operasi pada perangkat Anda_



* Name : Intel Core i7 855U
* Code Name : Kaby Lake-U/Y
* Max TDP : 15.0 W
* Package : Socket 1356 FCBGA
* Technology :  14 nm
* Core VID : 0.582 V
* Specification : Prosesor Intel® Core™ i7-8550U CPU @ 1.80GHz
* Family : 6
* Ext Family : 6
* Intruction : MMX, SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2,EM64T,VT-x,AES,AVX,AVX2,FMA3.
* Core Speed : 797.85MHz
* Multiplier : x 8.0 (4– 40)
* BUS speed : 99.73 MHz
* Cache
* a.      Level1 :4 x 32Kbytes
* b.      Level2 :4 x 256Kbytes
* c.      Level3 :8 Mbytes


_3.langkah-langkah untuk melakukan istalasi NodeJS pada sistem operasi komputer Anda._

1. Pertama download terlebih dahulu teknologi nodeJS di https://nodejs.org/en/
2. Selanjutnya adalah download sesuai ekosistem sistem operasi pada perangkat anda 
3. kemudian pilih yang recommended for most users untuk windows (x64)
4. Jalankan file msi yang sudah didownload.
5. Ikuti petunjuk dan User Agreement. Dan tunggu sampai installasi selesai

_4.Cantumkan hasil instalasi berupa screenshot versi nodejs dan npm yang berhasil dipasang_

<img width="684" alt="NodeJS" src="https://user-images.githubusercontent.com/62320636/76926683-867d3580-690f-11ea-86c8-a9d79efd300a.PNG">
<img width="676" alt="Npm" src="https://user-images.githubusercontent.com/62320636/76926698-93018e00-690f-11ea-93d6-8300f99db6f5.PNG">
