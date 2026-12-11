Folder Musik Latar Undangan
===========================

Secara bawaan, template ini memutar melodi ambient lembut berbasis Web Audio API
sehingga langsung berfungsi 100% offline tanpa error 404.

Jika Anda ingin menggunakan lagu pilihan sendiri (.mp3 / .m4a / .ogg):
1. Salin file musik Anda ke folder ini, misalnya: assets/audio/music.mp3
2. Buka file js/config.js
3. Ubah bagian audio.src menjadi:
   src: "assets/audio/music.mp3"
