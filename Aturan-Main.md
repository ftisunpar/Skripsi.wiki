Artikel ini menjelaskan aturan main bimbingan skripsi 1 & 2 dengan dosen Pascal Alfadian Nugroho:

# Aturan Koordinator

Aturan2 yang diberikan oleh koordinator Skripsi 1 & 2 tetap berlaku, dan harus Anda ikuti.

# Proposal

Sebelum memulai penelitian, saya (dan Anda sendiri) harus yakin bahwa akan bisa menyelesaikan Skripsi ini. Salah satu caranya adalah dengan menyusun proposal / rencana kerja. Formatnya bisa mengikuti yang diberikan koordinator, tetapi di proposal itu Anda harus bisa menujukkan ke saya bahwa Anda sudah tahu apa yang mau Anda buat, lakukan, dan harus dipelajari. Jadi, tidak ada fitur yang "lihat nanti".

# Target Pencapaian

Bersama saya, target pencapaian diseragamkan, yaitu:

* Skripsi 1 / sebelum UTS: Bab 1 (Pendahuluan) & Bab 2 (Dasar Teori)
* Skripsi 1 / sebelum UAS: Bab 3 (Analisis)
* Skripsi 2 / sebelum UTS: Bab 4 (Perancangan)
* Skripsi 2 / sebelum UAS: Bab 5 (Implementasi & Pengujian) & 6 (Kesimpulan)

Definisi pencapaian adalah sudah direview dan disetujui oleh saya, artinya Anda sudah menyelesaikan dua minggu sebelumnya supaya bisa saya review. Makin cepat makin baik, dan tidak menutup kemungkinan jika 1 target sudah tercapai, langsung maju ke berikutnya.

Pengambilan kedua pada umumnya tidak dilayani, dan hanya diijinkan jika progres sudah mencapai 90% pada saat pengambilan pertama.

Skripsi bersama saya _bukan sekedar menulis dokumen_. Subbab2 berikut menjelaskan ekspektasi saya pada setiap target.

## Pendahuluan

Selain dokumen, di sini saya mengharapkan Anda sudah tahu jelas program apa yang ingin Anda buat, ilmu-ilmu apa yang harus dipelajari, library apa saja yang digunakan, arsitektur sistem, dan lain sebagainya.

## Dasar Teori

Selain dokumen, saya juga mengharapkan Anda sudah menguasai teori2 yang akan digunakan. Seringkali di tahap ini Anda sudah mulai coding, bukan untuk membuat program jadi tetapi untuk memahami cara kerja teori yang Anda gunakan. Sebagai contoh, jika Anda menggunakan Google Maps API for Android, Anda _sendiri_ diharapkan sudah bisa membuat program yang menampilkan peta, marker, polyline, dan sebagainya.

Referensi diambil dari sumber yang paling utama. Seringkali itu artinya mengambil dari website resminya, dan Anda boleh membuatnya seakan-akan referensi dari buku.

Beberapa contoh referensi yang saya harapkan:

* Android Developers (http://developer.android.com)
* Google Maps Javascript API v3 (https://developers.google.com/maps/documentation/javascript/)
* PHP Documentation (http://php.net/docs.php)

Referensi yang saya hindari:

* Buku "Android Apps for Absolute Beginners"
* Situs tutorial seperti http://www.w3schools.com/googleAPI/
* Stack Overflow seperti http://stackoverflow.com/questions/6326696/connecting-to-mysql-using-php

Bukan berarti Anda tidak boleh belajar dari referensi yang saya hindari. Boleh untuk mengenal, tetapi pada akhirnya Anda harus mempelajari sumber utama nya, dan menjelaskan kembali di bab 2.

## Analisis

Di bab ini, Anda menganalisis semua dasar teori yang telah Anda pelajari di tahap sebelumnya, contoh:

* Aplikasi Android mau dibuat di versi berapa, dan alasannya kenapa?
* Mau dibuat dalam bentuk Activity, Service, dll? kenapa?
* Google Maps mau ditampilkan dalam bentuk apa (normal / satelite / hybrid)? Marker dipakai untuk menunjukkan apa? dll...
* Menyimpan di database seperti apa? Minimal ada ER Diagram

Semua alasan (jawaban atas pertanyaan mengapa) harus secara logis mengacu dari bab 2.

Jika ada analisis program sejenis, bukan sekedar membandingkan, tetapi harus juga melihat pelajaran apa yang bisa dipetik dari program sejenis, yang nantinya bisa diimplementasikan ke program yang dibuat.

Biasanya juga ada use case diagram dan class diagram sederhana (atribut-atributnya saja).

## Perancangan

Di sini Anda mulai merancang program yang Anda buat, misalnya:

* Protokolnya mau dibuat seperti apa?
* Kelas-kelasnya dijelaskan lebih menyeluruh, class diagram sekarang mengandung method-methodnya juga
* Tabel-tabel apa saja yang dipakai, field-fieldnya apa saja beserta tipenya.
* Mock-up tampilan (bukan screenshot), bisa pakai paint, http://gomockingbird.com atau kalau punya duit bisa coba Balsamiq (https://balsamiq.com/)

## Implementasi & Pengujian

### Implementasi

Seperti biasa di sini dijelaskan lingkungan implementasi yang Anda gunakan.

Di bab ini Anda juga bisa menjelaskan kendala-kendala apa saja yang Anda temui saat implementasi.

Biasanya, dokumen di bab ini tidak terlalu tebal, tetapi programnya yang lebih penting.

### Pengujian

Awali subbab ini dengan penjelasan mengenai pengujian itu sendiri: apa yang Anda lakukan, apa ukurannya berhasil / tidak, berapa kali dilakukan, dll.

Akan sangat baik jika hasil pengujian eksperimental ditampilkan dalam bentuk grafik, sehingga dapat langsung dianalisa. Jangan lupa buat kesimpulan sederhana dari setiap pengujian eksperimental (misal: makin kecil delay, makin halus animasi yang dihasilkan).

## Kesimpulan

Bagian paling akhir dan seharusnya paling mudah. Diingat saja bahwa kesimpulan menjawab rumusan masalah yang ada di bab 1.

# Progress

Bimbingan biasanya dilakukan +/- 2 minggu sekali @1 jam, dengan janji terlebih dahulu. Sebelum bimbingan, Anda wajib melakukan commit progress Anda dan push ke GitHub. Dengan begitu, saya bisa melihat progress Anda dengan mudah, dan Anda pun tidak perlu repot2 membawa dokumen maupun file programnya (kecuali jika perlu software khusus).

# Workload

Anda dibebaskan mengatur jam kerja Anda sendiri, tetapi saran saya di Skripsi 1 Anda rata-rata menghabiskan waktu 2-3 jam per hari untuk mengerjakan Skripsi, dan di Skripsi 2 3-4 jam per hari.