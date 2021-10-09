# Berikut ini penjelasan singkat untuk tiap masalah pada 10 masalah yang diberikan
### Problem 1 - Membuat object 2D berbentuk lingkaran
Untuk masalah ke-1, kita tinggal memasukkan sebuah gameobject 2d ke dalam scene di unity melalui hierarchy window. Klik kanan pada hierarchy > 2D Object > Sprite. Selanjutnya, dalam inspector mode kita ganti spritenya menjadi Knob (Asset bawaan dalam unity berbentuk lingkaran/titik berwarna putih) lalu kita sesuaikan dengan warna yang diinginkan misalnya warna hitam mengikuti contoh tampilan di modul course.

### Problem 2 - Membuat object lingkaran bergerak dengan kecepatan konstan
Masalah ke-2 adalah membuat gameobject sebelumnya yang sudah dibuat agar memiliki kemampuan untuk bergerak secara konstan ke suatu arah tertentu. Disini, solusi yang dapat diberikan adalah salah satunya dengan menambahkan rigidbody ke object tersebut dan membuat script baru bernama PlayerController.cs lalu isi script tersebut dengan class method Awake() dan FixedUpdate(). Untuk lengkapnya bisa dilihat pada script di branch dev2. Alasan memilih penggunaan rigidbody ketimbang transform karena pada problem berikutnya rigidbody komponen akan digunakan untuk dapat mengontrol gerakan object dari input player.

### Kesimpulan
Penjelasan yang diberikan adalah menurut pandangan peserta sebagai newbie yang masih perlu banyak belajar! Maka jika ada kesalahan atau ketidaktepatan di dalam penjelasan mohon berkenan untuk dikoreksi.