## Jendela Setting

![image](https://user-images.githubusercontent.com/58993868/159240098-bb3a69d2-0e77-46dc-a3d7-454391d27186.png)
:----------:

Jendela setting dapat dibuka melalui ikon userscript manager (tampermokey atau violentmonkey) saat berada di situs kaskus. Saat script aktif maka akan terdapat pilihan _"Open settings"_. Setting akan hanya akan tersimpan jika menekan tombol _Save_.

***

### Homepage & Channel  
Fitur pada halaman homepage dan Channel.

#### Hot Thread lebih lebar
Memindahkan kolom _Obrolan Hangat_ ke sebelah kanan dan mengisi bagian kiri yang kosong untuk kolom _Hot Thread_, sehingga halaman homepage dan channel terlihat lebih lenggang. Tampilan Hot Thread akan terlhat lebih baik jika menggunakan mode thumbnail.  

**Default: `aktif`**

![image](https://user-images.githubusercontent.com/58993868/157245499-280964f4-7297-4d33-874f-7aac3af25e4b.png)
:----------:

***

### Forum
Fitur pada halaman forum yang berisi daftar thread.

#### Tujuan Go to Last Post
Mengubah tujuan dari tombol _Go to last post_.  

**Pilihan: `Halaman Terakhir | Context Post | Default`**  
**Default: `Default`**

* **`Halaman Terakhir`**  
  Pergi ke post terakhir di halaman terakhir. Tidak bisa menggunakan "klik kanan buka di tab baru". Jika ingin membuka di tab baru, gunakan fitur Buka _Go to Last Post_ di tab baru
* **`Context Post`**  
  Jika _last post_ merupakan sebuah reply (balasan di nested comments), maka akan diredirect ke context post dari reply tersebut. Tujuannya agar kaskuser bisa memahami konteks dari percakapan tersebut sebelum melihat replynya.
* **`Default`**  
  Tidak merubah apapun.

![image](https://user-images.githubusercontent.com/58993868/157265373-a6ab26b5-a7fc-4340-a50f-15262a0dfc81.png)
:----------:

***

#### Go to Last Post di tab baru
Membuka _last post_ di tab baru saat mengklik tombol _Go to Last Post_.  

**Default: `aktif`**

***

### Thread
Fitur pada halaman thread

#### Sembunyikan post yang dihapus
Menyembunyikan (lebih tepatnya menghapus) post yang dihapus oleh Moderator Kaskus agar thread terlihat lebih bersih. Juga berlaku pada reply.

**Pilihan: `Hanya post tanpa nested comment | Post beserta nested commentsnya | Tidak`**  
**Default: `Hanya post tanpa nested comment`**

* **`Hanya Post tanpa nested comment`**  
  Hanya menyembunyikan _post yang dihapus_ jika post tersebut tidak memiliki nested comments.
* **`Post beserta nested commentsnya`**  
  Sembunyikan seluruh _post yang dihapus_ termasuk post yang memiliki nested comments.
* **`Tidak`**  
  Tidak menyembunyikan apapun.

***

#### Floating Action Button
Akses kotak quick reply lebih cepat dengan menggunakan tombol Floating Action Button.  

**Default: `aktif`**  

![fab quick reply](https://user-images.githubusercontent.com/58993868/157253169-8bbf286b-50d1-4e85-8148-1b297d0b8b4b.png)
:----------:

***

#### Go to Page
Pindah ke halaman berapa pun dengan menginput nomor halaman thread. Terdapat pada navigasi halaman di atas dan di bawah.

**Default: `tidak aktif`**

![image](https://user-images.githubusercontent.com/58993868/157254556-04f7f0c6-8e32-42bf-9e8f-14c036d83716.png)
:----------:

***

### Nested Comments
Fitur spesifik pada nested comments dalam thread.

#### Buka nested comments otomatis
Membuka nested comments secara otomatis saat loading.  

**Pilihan: `Hanya post | Termasuk post yang dihapus | Tidak`**  
**Default: `Hanya post`**  

* **`Hanya Post`**  
  Buka seluruh nested comments kecuali nested comments pada post yang telah dihapus. 
* **`Termasuk post yang dihapus`**  
  Buka seluruh nested comments termasuk nested comments pada post yang telah dihapus. Jika pada setting _Sembunyikan Post yang Dihapus_ memilih _Post beserta nested commentsnya_, maka setting ini akan diabaikan.
* **`Tidak`**  
  Tidak membuka apapun.

***

#### Aturan jumlah balasan  
Membuka nested comments otomatis saat loading termasuk operasi yang cukup memberatkan loading terutama pada PC yang kurang powerful. Maka, untuk mengurangi beban loading, setting ini dibuat untuk mengatur nested comments mana saja yang akan dibuka berdasarkan jumlah balasannya.  

**Pilihan: `1...20+`**  
**Default: `12`** 

* **`1...19`**  
  Buka nested comments jika balasan kurang dari atau sama dengan angka yang dipilih.  
* **`20+`**  
  Buka nested comments dengan balasan 20 atau lebih.

#### _Special rule_  
Saat membuka thread dari url `/post/{post_id}` dan `/lastpost/{thread_id}`, dua post di atas dari post yang dituju akan mengabaikan setting buka nested comments sehingga nested commentsnya tidak terbuka saat loading. Tujuannya agar post yang dituju tidak terdorong ke bawah.

***

#### Scroll behavior  
Scroll behaviour untuk tombol _Scroll to top/bottom_. Tidak ada hubungannya dengan nested comments mode scroll.  

**Pilihan: `instant | smooth`**  
**Default: `instant`**  

* **`instant`**  
  Scroll secara instant tanpa transisi. Pada PC yang kurang _powerful_, sebaiknya gunakan pilihan ini untuk menghindari lag terutama pada thread yang berat.
* **`smooth`**  
  Scroll dengan transisi smooth.

***

#### Nested Comments mode scroll  
Gunakan mode scroll pada nested comments agar thread tidak terlalu panjang.  

**Default: `aktif`**  

![image](https://user-images.githubusercontent.com/58993868/157267236-dc5e8685-3ded-400b-824e-44cb47145ae1.png)
:----------:

***

#### Tampilkan pemberi reputasi  
Lihat pemberi reputasi pada reply (balasan).   

**Default: `aktif`**  

![image](https://user-images.githubusercontent.com/58993868/159240654-8ac7d916-803a-4733-a2bc-5cdb40287235.png)
:----------:
