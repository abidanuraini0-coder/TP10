

<img width="1430" height="782" alt="image" src="https://github.com/user-attachments/assets/68bc8ea0-8878-44fb-98b7-03c0de56b72a" />
<img width="1292" height="932" alt="Screenshot 2026-11-03 144016" src="https://github.com/user-attachments/assets/170b8205-e907-423f-98f8-a295fbf50cb7" />

 # Character Manager

## Deskripsi Project
Character Manager adalah aplikasi berbasis Java Swing yang digunakan untuk mengelola data karakter. Aplikasi ini memiliki informasi karakter seperti nama, tipe karakter, level, Hit Points (HP), dan Mana.

## Struktur Project

```text
CharacterManager/
├── scr/
│   └── com/unpri/charactermanager/
│       ├── Main.java
│       ├── model/
│       │   ├── Character.java
│       │   ├── CharacterManager.java
│       │   └── CharacterType.java
│       └── view/
│           ├── AppTheme.java
│           └── MainWindow.java
└── README.md
```

## Fitur Aplikasi
- Menampilkan data karakter.
- Mengelola informasi karakter.
- Menggunakan tipe karakter yang berbeda.
- Menyimpan informasi level, HP, dan Mana.
- Menampilkan antarmuka menggunakan Java Swing.

# TP10 – Dokumentasi dan Penjelasan Program

## 1. Mengapa Warna Disimpan di AppTheme?

Warna disimpan di dalam class AppTheme karena warna merupakan bagian dari tampilan aplikasi, bukan data utama karakter. Jika warna dimasukkan ke dalam class Character, maka class model akan bergantung pada kebutuhan tampilan antarmuka.

Dengan menggunakan AppTheme, pengaturan warna dapat dilakukan di satu tempat. Jika ingin mengganti tema aplikasi, kita tidak perlu mengubah kode pada class Character. Cara ini membuat kode lebih rapi, mudah dipahami, dan lebih mudah dikembangkan.

## 2. Dua Properti Tambahan dan Alasannya

**a. HitPoints (HP)**

HitPoints digunakan untuk menyimpan jumlah darah atau kesehatan karakter. Properti ini berguna untuk mengetahui kondisi karakter ketika digunakan dalam permainan. Jika HP mencapai nol, karakter dapat dianggap kalah atau tidak dapat melanjutkan pertarungan.

**b. Mana**

Mana digunakan untuk menyimpan jumlah energi sihir yang dimiliki karakter, terutama karakter dengan tipe MAGE. Properti ini dapat digunakan untuk membedakan kemampuan karakter penyihir dengan tipe karakter lainnya.

## 3. Penjelasan Alur Program

Program dimulai dari class Main.java sebagai titik awal aplikasi. Pada bagian ini, program membuat beberapa objek Character dan menyiapkan data karakter yang akan ditampilkan.

Setelah data karakter dibuat, Main.java mengirimkan daftar karakter tersebut ke MainWindow.java. Selanjutnya, MainWindow menampilkan data karakter melalui antarmuka Java Swing.

Class Character bertugas menyimpan informasi setiap karakter, sedangkan CharacterType digunakan untuk menentukan tipe karakter. CharacterManager digunakan untuk mengelola kumpulan karakter.

Dengan pembagian tersebut, data karakter dan tampilan aplikasi memiliki tanggung jawab yang berbeda. Pada versi kode saat ini, belum ditemukan class Controller yang terpisah. Alur aplikasi masih diatur melalui Main.java dan MainWindow.java.

## 4. Pemisahan Tanggung Jawab Program

Pemisahan tanggung jawab dilakukan agar setiap class memiliki tugas yang lebih jelas.

- **Model:** Menyimpan dan mengelola data karakter.
- **View:** Menampilkan data karakter kepada pengguna melalui antarmuka Java Swing.
- **Main:** Menjadi titik awal program dan menghubungkan pembuatan data dengan tampilan aplikasi.

Pemisahan ini membantu program agar lebih mudah dipahami, diperbaiki, dan dikembangkan.

## 5. Kesimpulan

Melalui project Character Manager, saya memahami cara membuat aplikasi Java Swing dengan pembagian class berdasarkan tanggung jawabnya. Saya juga mempelajari penggunaan properti tambahan seperti HP dan Mana serta pengaturan warna melalui AppTheme.

Project ini menjadi latihan untuk memahami pengelolaan objek, struktur program Java, dan pemisahan antara data dengan tampilan aplikasi.

## Screenshot Aplikasi

### Screenshot 1
![Screenshot 1](https://github.com/user-attachments/assets/68bc8ea0-8878-44fb-98b7-03c0de56b72a)

### Screenshot 2
![Screenshot 2](https://github.com/user-attachments/assets/170b8205-e907-423f-98f8-a295fbf50cb7)

### Screenshot 3
![Screenshot 3](https://github.com/user-attachments/assets/361cba9b-c2e7-437f-988b-a8e475d32ad8)

### Screenshot 4
![Screenshot 4](https://github.com/user-attachments/assets/3315b318-c26c-4240-b9cf-032b43ecc193)

## Dokumentasi Jawaban TP10

[Google Docs – Dokumentasi TP10](https://docs.google.com/document/d/1Ae24Qe-mdm-QX66V7TuVpmcLjVM-nJauDNHYF5Ktllc/edit?usp=sharing)

https://docs.google.com/document/d/1Ae24Qe-mdm-QX66V7TuVpmcLjVM-nJauDNHYF5Ktllc/edit?usp=sharing
