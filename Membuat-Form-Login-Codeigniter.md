Apa itu CodeIgniter

![1](https://user-images.githubusercontent.com/62317755/86827030-b1a4b400-c0bb-11ea-92a0-0d4f7c79635f.jpg)

CodeIgniter adalah sebuah web application network yang bersifat open source yang digunakan untuk membangun aplikasi php dinamis.

CodeIgniter menjadi sebuah framework PHP dengan model MVC (Model, View, Controller) untuk membangun website dinamis dengan menggunakan PHP yang dapat mempercepat pengembang untuk membuat sebuah aplikasi web. Selain ringan dan cepat, CodeIgniter juga memiliki dokumentasi yang super lengkap disertai dengan contoh implementasi kodenya. Dokumentasi yang lengkap inilah yang menjadi salah satu alasan kuat mengapa banyak orang memilih CodeIgniter sebagai framework pilihannya. Karena kelebihan-kelebihan yang dimiliki oleh CodeIgniter, pembuat PHP Rasmus Lerdorf memuji CodeIgniter di frOSCon (Agustus 2008) dengan mengatakan bahwa dia menyukai CodeIgniter karena “it is faster, lighter and the least like a framework.”

CodeIgniter pertamakali dikembangkan pada tahun 2006 oleh Rick Ellis. Dengan logo api yang menyala, CodeIgniter dengan cepat “membakar” semangat para web developer untuk mengembangkan web dinamis dengan cepat dan mudah menggunakan framework PHP yang satu ini.

Fitur-Fitur Code Igniter
- Framework berbasis Model-View-Controller (MVC)
- Support terhadap mayoritas jenis Database
- Mendukung Query Builder
- Bersifat Independent
- Validasi Form dan Data
- Session Management
- Mengamankan website dari XSS (Cross site scripting)
- File Uploading class

Keuntungan Code Igniter

- Cepat, Ringan, dan dapat diandalkan
- Codeigniter adalah cara paling mudah untuk memanfaatkan program modular
- PHP Codeigniter kompatibel dengan sebagian besar server web, berbagai sistem operasi dan platform.
- Dapat digunakan di banyak sistem manajemen database
- Code Igniter memiliki bahasa program yang sama dengan yang digunakan pada website
- Memiliki komunitas besar, jadi kamu bisa dengan mudah mencari informasi ketika mengalami kesulitan di Code Igniter
- Kompatible dengan berbagai jenis database
- Ramah pemula dengan menghadirkan dokumentasi User_Guide

Alur Kerja Framework CodeIgniter

![2](https://user-images.githubusercontent.com/62317755/86829118-3bee1780-c0be-11ea-88e1-aef68222fc74.jpg)

- Index.php: Index.php disini berfungsi sebagai file pertama dalam program yang akan dibaca oleh program.
- The Router: Router akan memeriksa HTTP request untuk menentukan hal apa yang harus dilakukan oleh program.
- Cache File: Apabila dalam program sudah terdapat “cache file” maka file tersebut akan langsung dikirim ke browser. File cache inilah yang dapat membuat sebuah website dapat di buka dengan lebih cepat. Cache file dapat melewati proses yang sebenarnya harus dilakukan oleh program codeigniter.
- Security: Sebelum file controller di load keseluruhan, HTTP request dan data yang disubmit oleh user akan disaring terlebih dahulu melalui fasilitas security yang dimiliki oleh codeigniter.
- Controller: Controller akan membuka file model, core libraries, helper dan semua resources yang dibutuhkan dalam program tersebut.
- View: Hal yang terakhir akan dilakukan adalah membaca semua program yang ada dalam view file dan mengirimkannya ke browser supaya dapat dilihat. Apabila file view sudah ada yang di “cache” maka file view baru yang belum ter-cache akan mengupdate file view yang sudah ada.

- Membuat Form Login

Software Requirement

- XAMPP : XAMPP merupakan web server open source yang berjalan pada sistem operasi cross-platform Windows, Linux, MacOS dan database di localhost komputer. 

 Terlebih dahulu yang kita siapkan adalah menginstal XAMPP https://www.apachefriends.org/index.html apabila sudah di instal kita jalankan Web Serve nya dengan menjalankan Apache dan MySql.

![6](https://user-images.githubusercontent.com/62317755/86833673-0b10e100-c0c4-11ea-8ad0-35195a0c4565.JPG)

- Composer : Composer adalah program untuk manajemen proyek PHP dan agar kita bisa menginstal Codeigniter melalui comenpront pada komputer.

Setelah itu kita lanjut dengan menginstal Composer https://getcomposer.org/

![3](https://user-images.githubusercontent.com/62317755/86834025-85d9fc00-c0c4-11ea-8c1c-fbb2eb9bb6a2.JPG)

- CodeIgniter : Menginstal CodeIgniter pada file XAMPP dan pilih file htdocs untuk membuat file CodeIgniternya https://codeigniter.com/

![4](https://user-images.githubusercontent.com/62317755/86834701-537cce80-c0c5-11ea-9fd9-1aec0192f598.JPG)

Untuk menjalankan servenya kita ketik pada comenpront komputer kita dengan menulis php spark serve

![5](https://user-images.githubusercontent.com/62317755/86834711-55469200-c0c5-11ea-89db-8c26ebd9a89f.JPG)

- Visual Studio Cose : Code Editor https://code.visualstudio.com/

- Tampilan Form Login Pagenya

![7](https://user-images.githubusercontent.com/62317755/86835827-deaa9400-c0c6-11ea-9139-0fefef2a3351.JPG)

- Tampilan Skrip Controller login.

![16](https://user-images.githubusercontent.com/62317755/86948384-415b6880-c177-11ea-97a4-433d018c6243.JPG)

- Tampilan skrip View login.

![17](https://user-images.githubusercontent.com/62317755/86949926-9dbf8780-c179-11ea-8ff9-1248b031424c.JPG)

- Tampilan Create an Account.

![8](https://user-images.githubusercontent.com/62317755/86950836-e4fa4800-c17a-11ea-960e-3b4886dcfc15.JPG)

- Tampilan Skrip Controller registration.

![19](https://user-images.githubusercontent.com/62317755/86950660-a06eac80-c17a-11ea-85c5-4fb8df77f362.JPG)

- Tampilan skrip View registration

![18](https://user-images.githubusercontent.com/62317755/86950649-9e0c5280-c17a-11ea-9bec-ea58462a7df6.JPG)

- Setelah kita berhasil melakukan Register Account, maka kita selanjutkan akan di arahkan kembali ke halaman login page dan melakukan login account kita.

![10](https://user-images.githubusercontent.com/62317755/86951503-d5c7ca00-c17b-11ea-9714-8341e7cc5b30.JPG) 

- Setelah kita melakukan login account maka selanjutnya kita akan berada pada halaman utamannya.

![11](https://user-images.githubusercontent.com/62317755/86952888-d9f4e700-c17d-11ea-8181-d2f3039c144b.JPG)

- Tampilan Skrip Controller index.

![15](https://user-images.githubusercontent.com/62317755/86948376-3ef90e80-c177-11ea-933c-37ef3688b00a.JPG)

- Tampilan skrip View index

![20](https://user-images.githubusercontent.com/62317755/86953425-a1094200-c17e-11ea-8539-eff0925a5096.JPG)

- Apabila kita akan melakukan logout maka tampilanya seperti ini.

![13](https://user-images.githubusercontent.com/62317755/86953678-f34a6300-c17e-11ea-801f-14340f93c629.JPG)

dan kita klik tombol logoutnya dan akan kembali ke menu login page.

![14](https://user-images.githubusercontent.com/62317755/86953805-25f45b80-c17f-11ea-9861-1b26309e4a2f.JPG)

- Tampilan Skrip Controller logout.

![21](https://user-images.githubusercontent.com/62317755/86954011-7ff52100-c17f-11ea-998b-c7f810cf2de6.JPG)

- Tampilan dari Data Basenya.

![22](https://user-images.githubusercontent.com/62317755/86954779-c8f9a500-c180-11ea-9e32-4c7df9af4354.JPG)












