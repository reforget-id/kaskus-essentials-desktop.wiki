## Fitur

* **Tampilan Hot Thread yang lebih lebar pada halaman Homepage dan Channel** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#hot-thread-lebih-lebar) 
* **Tombol single quote di post dan single/multi quote di dalam reply** [Lihat Penjelasan](#single-quote) 
* **Redirect url `show_post` tanpa parameter `child_id` dari notifikasi** [Lihat Penjelasan](#post-redirect)
* **Floating action button untuk kotak quick reply** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#floating-action-button) 
* **Menyembunyikan post yang dihapus oleh moderator** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#sembunyikan-post-yang-dihapus) 
* **Membuka nested comments saat loading secara otomatis** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#buka-nested-comments-otomatis) 
* **Memoles sedikit tampilan reply dan nested comments** [Lihat Penjelasan](#nested-comments)
* **Nested comments mode scroll** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#nested-comments-mode-scroll) 
* **Tombol navigasi scroll to top/bottom di dalam nested comments** [Lihat Penjelasan](#scroll-to-button)  
* **Fitur Go to Page di dalam thread** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#go-to-page) 
* **Membuka last post di tab baru** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#go-to-last-post-di-tab-baru) 
* **Mengubah tujuan dari tombol "Go to lastpost"** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#tujuan-go-to-last-post) 
* **Melihat pemberi reputasi di reply** [Lihat Setting](https://github.com/reforget-id/kaskus-essentials-desktop/wiki/Setting#tampilkan-pemberi-reputasi)

## Todo
* Quote in Reply (normal quote di dalam nested comments)
* Kaskus Plus Smilies

***

## Fitur Default
Fitur default adalah fitur yang aktif secara default tanpa ada pengaturan untuk mengaktifkan maupun menonaktifkannya.

#### Single Quote  
Sesuai namanya, fitur ini digunakan untuk membalas postingan seseorang dengan cara mengutip post tersebut di postingan baru. Normalnya, Kaskus hanya memperbolehkan untuk mengutip lebih dari satu post atau biasa disebut dengan Multi Quote. Jika hanya satu post maka akan dianggap sebagai reply (balasan). Tombol single quote dan multi quote juga ditambahkan ke dalam reply di nested comments. Sangat Berguna jika pembicaraan di dalam nested comments mulai _out of topic_.  

![image](https://user-images.githubusercontent.com/58993868/156923958-80eb3d06-1f64-49fa-8713-9da90708edb0.png)  
:----------:
![image](https://user-images.githubusercontent.com/58993868/156924031-208465c8-9f8f-4ebf-8bc1-5a3806844606.png)

***

#### Post Redirect  
Jika ada sebuah notifikasi yang mengutip post kita (quote, bukan reply), maka akan _diredirect_ dari halaman single post ke halaman thread. Tujuannya agar kita bisa langsung masuk ke dalam thread. Secara detail, post dengan path url `/show_post/*` tanpa parameter `child_id` akan _diredirect_ ke url `/post/`.  
Dari  
```https://www.kaskus.co.id/show_post/{post_id}/ref=notification```  
menuju ke  
```https://www.kaskus.co.id/post/{post_id}#post{post_id}```

* `child_id` : id dari sebuah reply
* `post_id` : id dari sebuah post

***

#### Nested Comments  
Di setiap reply dan juga bagian reputasi diberikan garis pemisah agar kaskuser bisa melihat reply dengan nyaman. Ukuran kotak small reply juga sedikit diperbesar agar lebih nyaman saat mengetik.

![image](https://user-images.githubusercontent.com/58993868/156924289-813c940f-be11-471d-be09-ea6caf806571.png)
:----------:
***

#### Scroll to Button  
Tombol Scroll to Top/Bottom terdapat di dalam nested comments. Berfungsi sebagai tombol pintasan untuk menuju ke reply pertama maupun reply terakhir. Dengan mengatur setting [scroll behavior](https://github.com/reforget-id/kaskus-essentials-desktop/wiki) pada jendela setting, kita bisa memilih untuk menggunakan mode 'instant' atau 'smooth' saat scroll dilakukan.

![image](https://user-images.githubusercontent.com/58993868/156924230-be8006ba-2359-4b61-9e45-f7071f775472.png)
:----------:
![image](https://user-images.githubusercontent.com/58993868/156924248-2f1082c0-399e-44ec-9f66-b5dab67564ad.png)

