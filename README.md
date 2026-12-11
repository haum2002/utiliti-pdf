# Utility PDF

**Status: Beta** — ciri, keserasian dan terjemahan masih boleh berubah. Prerelease terkini: **v3.0-alfa17**.

Koleksi **54 alat PDF dan utiliti** dalam satu fail HTML, direka untuk digunakan terus melalui pelayar tanpa pemasangan aplikasi.

🌐 **Laman web:** https://haum2002.github.io/utility-pdf/ · [Semua release](https://github.com/haum2002/utility-pdf/releases)

## Tentang projek

Utility PDF menghimpunkan alat pemprosesan PDF dan utiliti umum dalam satu aplikasi HTML. Antara muka menyediakan pemilih bahasa; terjemahan dan kandungan mungkin berbeza mengikut versi.

Kumpulan alat merangkumi:

- Tukar dokumen, imej, hamparan, persembahan dan fail PDF.
- Susun, gabung, pecah, potong, mampat dan baiki PDF.
- Tera air, anotasi, tandatangan, redaksi dan borang PDF.
- Urus metadata, kata laluan, hash dan privasi dokumen.
- Edit, mampat, ubah saiz, pangkas dan tingkatkan imej.
- Urus fail ZIP, audio, JSON, Base64, warna, kod QR, unit, nota dan papan putih.

Ciri dan keserasian bergantung pada pelayar serta peranti. Semak maklumat dalam aplikasi untuk mengetahui cara setiap alat mengendalikan fail.

## Penggunaan dalam talian dan luar talian

**Dalam talian:** buka [laman projek](https://haum2002.github.io/utility-pdf/) dan pilih alat. Sambungan diperlukan untuk melawati atau memuat turun laman.

**Luar talian:** muat turun fail HTML lengkap daripada [halaman Releases](https://github.com/haum2002/utility-pdf/releases), simpan pada peranti, kemudian buka dengan pelayar web. Aplikasi membenamkan kod dan pustaka yang diperlukan; alat yang tidak memerlukan perkhidmatan luaran boleh digunakan tanpa internet selepas dimuat turun.

Tidak semua alat atau ciri semestinya berfungsi dalam setiap persekitaran luar talian. Kamera, perkongsian fail, pekerja latar dan pembukaan fail setempat berbeza mengikut sistem operasi serta pelayar. Pratonton dalam aplikasi sembang/e-mel atau aplikasi fail mungkin menyekat skrip; buka fail terus dalam pelayar yang disokong. Penggunaan luar talian atau pemprosesan setempat bukan jaminan keselamatan mutlak.

## Penerbitan release dan GitHub Pages

GitHub Pages menggunakan **GitHub Actions**. Apabila prerelease atau release diterbitkan, workflow `Deploy release HTML to GitHub Pages` memuat turun aset HTML release, menerbitkannya sebagai `index.html`, dan mengemas kini laman utama.

Untuk penerbitan automatik, sertakan **tepat satu** aset HTML dengan nama yang bermula `Alat.PDF.Luar.Talian` dan berakhir `.html` pada setiap release. Semak status deployment di tab **Actions**. Workflow juga boleh dijalankan secara manual dengan tag release sedia ada melalui input `release_tag`.

Penerbitan ke GitHub Pages tidak menulis semula `index.html` dalam branch `main`; ia mengemas kini laman web yang diterbitkan.

## Mendapatkan kod sumber

Pilih **Code → Download ZIP**, atau klon repository:

```bash
git clone https://github.com/haum2002/utility-pdf.git
```

Fail `index.html` dalam branch sumber mungkin berbeza daripada aset release terkini. Untuk mendapatkan versi release, gunakan fail HTML daripada [halaman Releases](https://github.com/haum2002/utility-pdf/releases).

## Privasi

Alat yang melaksanakan pemprosesan setempat mengendalikan fail pada peranti dan tidak menghantarnya ke pelayan sebagai sebahagian daripada proses itu. Perkara ini tidak semestinya terpakai kepada setiap alat atau perkhidmatan luaran. Semak maklumat dalam aplikasi dan jangan masukkan maklumat sulit sehingga anda memahami cara alat berkenaan berfungsi.

## Nota pembangun

Projek ini masih **beta**. Kandungan serta tingkah laku alat mungkin belum lengkap atau konsisten pada semua peranti dan pelayar.

Menurut maklumat yang diberikan oleh pemilik repository, kod sumber aplikasi ini dihasilkan sepenuhnya oleh AI agent tanpa penulisan kod oleh manusia. Kenyataan ini ialah atribusi projek; ia bukan pengesahan bebas terhadap sejarah setiap fail atau pustaka pihak ketiga yang dibenamkan.

## Hak cipta dan penggunaan

Copyright © 2026 haum2002. Hak cipta terpelihara.

Kecuali jika dinyatakan sebaliknya dalam fail atau notis tertentu, kandungan dan kod dalam repository ini dimiliki oleh pemilik repository. Repository ini tidak memberikan lesen terbuka atau kebenaran untuk menyalin, mengubah suai, mengedarkan semula, menerbitkan semula atau menggunakan kod bagi tujuan lain. Dapatkan kebenaran bertulis daripada pemilik sebelum penggunaan sedemikian. Notis ini tidak mengubah hak yang mungkin diberikan oleh lesen pihak ketiga yang disertakan dalam projek.

Jangan buang atau ubah notis hak cipta dan atribusi sedia ada apabila mendapat kebenaran menggunakan atau mengedarkan bahan projek.

## Sumbangan

Cadangan penambahbaikan dan laporan masalah boleh dihantar melalui [Issues](https://github.com/haum2002/utility-pdf/issues) atau [Pull Requests](https://github.com/haum2002/utility-pdf/pulls). Bincangkan syarat sumbangan dengan pemilik sebelum menghantar perubahan yang ingin dilesenkan secara berbeza.
