# owasp-juice-shop-reflected-Cross-Site-Scripting (XSS)
Reflected Cross-Site Scripting testing documentation on OWASP Juice Shop track-result parameter using Burp Suite Professional and browser validation

Deskripsi:
Reflected Cross-Site Scripting (Reflected XSS) adalah kerentanan keamanan aplikasi web yang terjadi ketika input yang dikirimkan oleh pengguna melalui permintaan HTTP (seperti parameter kueri URL) dipantulkan secara langsung ke dalam respons halaman atau diproses oleh kode sisi klien tanpa validasi, encoding, maupun sanitasi yang memadai. Apabila karakter khusus atau payload berbahaya tidak diamankan dengan tepat, peramban dapat merender dan mengeksekusi skrip tersebut dalam konteks sesi pengguna yang membuka tautan atau permintaan tersebut.

owasp-juice-shop-reflected-xss

Temuan kerentanan Cross-Site Scripting pada parameter pelacakan pesanan, catatan rekognisi, penilaian dampak, remediasi, dan referensi OWASP Top 10 pada OWASP Juice Shop ([http://172.17.0.1:3000](http://172.17.0.1:3000)) menggunakan Firefox dan Burp Suite Professional.

Ringkasan Temuan

* Jenis Kerentanan: Cross-Site Scripting pada Parameter Pelacakan Pesanan
* Aplikasi Target: OWASP Juice Shop ([http://172.17.0.1:3000](http://172.17.0.1:3000))
* Rute dan Parameter Terdampak: /#/track-result?id=
* Payload Bukti Konsep: <iframe src%3D"javascript:alert(`XSS`)">
* Perilaku yang Diamati: Nilai yang diberikan pada parameter id dipantulkan pada tampilan hasil pencarian di halaman pelacakan pesanan, dan pengujian payload melalui tautan pada rute tersebut memicu eksekusi JavaScript berupa kotak dialog alert yang menampilkan teks XSS pada origin [http://172.17.0.1:3000](http://172.17.0.1:3000).



Catatan Teknis dan Rekognisi

* Perilaku Rute Sisi Klien dan Pemantulan Input: Nilai pada parameter id di bawah rute /#/track-result?id= dipantulkan pada bagian judul hasil pencarian halaman pelacakan pesanan di Firefox, sedangkan permintaan langsung melalui Repeater ke / mengembalikan dokumen HTML dasar aplikasi dengan header respons seperti Access-Control-Allow-Origin: *, X-Content-Type-Options: nosniff, X-Frame-Options: SAMEORIGIN, dan X-Recruiting: /#/jobs.
* Pengamatan Burp Suite Pro: Pencatatan pada Logger dan pengujian ulang di Repeater menangkap permintaan GET ke /#/track-result?id=fe01-f885a0915b79f2a9 terhadap target [http://172.17.0.1:3000](http://172.17.0.1:3000) beserta detail cookie sesi dan header respons HTTP 200.
* Pengujian Intruder: Menyiapkan daftar payload XSS pada Intruder (Simple list, lebih dari 14 entri payload termasuk variasi img, iframe, svg, dan script) untuk menguji berbagai alternatif vektor injeksi serta mengamati kode status dan panjang respons.



Dampak

* Eksekusi JavaScript dalam Konteks Asal Aplikasi: Penyerang dapat menyusun tautan berisi payload pada parameter id di jalur /#/track-result?id= dan mengarahkan korban untuk membukanya, sehingga mengeksekusi kode di dalam origin [http://172.17.0.1:3000](http://172.17.0.1:3000).
* Risiko Paparan Data Sesi dan Penyimpanan Sisi Klien: Skrip yang berjalan dalam konteks origin aplikasi berpotensi mengakses data sisi klien yang tersedia (seperti cookie, penyimpanan lokal, atau token) maupun memicu interaksi lanjutan sesuai izin konteks peramban.
* Manipulasi Tampilan dan Rekayasa Sosial: Penyerang dapat mengubah elemen antarmuka halaman atau menampilkan dialog dan konten palsu untuk mengelabui pengguna saat mengunjungi tautan hasil pelacakan pesanan yang dimodifikasi.



Log Bukti

* Screenshot_2026-12-01_04_28_46_2.png: Tampilan Firefox pada [http://172.17.0.1:3000/#/track-result?id=fe01-f885a0915b79f2a9](https://www.google.com/search?q=http://172.17.0.1:3000/%23/track-result%3Fid%3Dfe01-f885a0915b79f2a9) yang menampilkan hasil pemantulan nilai parameter id pada bagian Search Results.


* Screenshot_2026-12-01_04_28_59_2.png: Logger Burp Suite Pro yang menampilkan riwayat permintaan GET dan respons HTTP 200 dengan header Access-Control-Allow-Origin: * serta X-Recruiting: /#/jobs.


* Screenshot_2026-12-01_04_29_07_2.png: Repeater Burp Suite Pro saat menguji permintaan GET /#/track-result?id=fe01-f885a0915b79f2a9 terhadap [http://172.17.0.1:3000](http://172.17.0.1:3000) dan menampilkan respons HTTP 200.


* Screenshot_2026-12-01_04_29_57_2.png: Jendela hasil serangan Intruder Burp Suite Pro yang menampilkan pengujian daftar payload XSS pada [http://172.17.0.1:3000](http://172.17.0.1:3000) beserta kode status dan panjang respons.


* Screenshot_2026-12-01_04_30_19_2.png: Tampilan Firefox pada [http://172.17.0.1:3000/#/track-result?id=](https://www.google.com/url?sa=E&source=gmail&q=http://172.17.0.1:3000/%23/track-result?id=) dengan payload iframe yang memicu kemunculan kotak dialog alert XSS.



Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
* OWASP Top 10:2021 - A03:2021 Injection ([https://owasp.org/Top10/A03_2021-Injection/](https://owasp.org/Top10/A03_2021-Injection/))
* OWASP Top 10:2017 - A7:2017 Cross-Site Scripting (XSS)
* CWE-79: Improper Neutralization of Input During Web Page Generation (Cross-site Scripting)
* OWASP Cross Site Scripting Prevention Cheat Sheet: [https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
* Dokumentasi OWASP Juice Shop: [https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/)

---

Tinggal salin ke `README.md` di repositori `owasp-juice-shop-reflected-xss` dan pastikan nama berkas tangkapan layar yang diunggah sesuai dengan daftar di bagian Log Bukti.
