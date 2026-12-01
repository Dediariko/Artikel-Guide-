# Standar Media Pendukung: Ilustrasi

**Berlaku:** semua situs — diputuskan pemilik 1 Des 2026 ~17:06–17:08 (room R&D).
**Status:** BERLAKU.
**Contoh acuan:** pilot ilustrasi formulir pendaftaran bet365 — `~/workspace/tmp-verif/ilustrasi-contoh-register/ilustrasi-formulir-pendaftaran-bet365.html` (md5 `60e74469ce2685aed1e3b21ae5e45aeb`).

## 1. Prinsip

1. **Ilustrasi saja cukup.** Media pendukung cukup berupa ilustrasi. Tidak perlu lagi mengejar screenshot asli — screenshot asli hanya dipakai bila sudah ada dan memang membuktikan sesuatu.
2. **Realistis seperti asli.** Ilustrasi meniru tampilan layar yang sebenarnya: tata letak, kolom, tombol, dan tulisan mengikuti layar aslinya.
3. **Label "Ilustrasi" saja.** Setiap ilustrasi diberi label **"Ilustrasi"** — cukup satu kata itu. Tanpa tambahan "bukan tangkapan layar" atau "bukan screenshot".
4. **Tanpa menyebut sumber referensi.** Ilustrasi tidak mencantumkan dari mana referensinya diambil, karena referensi dapat diambil dari mana saja. Daftar referensi hanya disimpan di catatan kerja internal (jejak verifikasi fakta), bukan untuk ditampilkan.
5. **Isi harus benar.** Teks, label, dan angka di dalam ilustrasi harus sesuai fakta terverifikasi. Tidak ada yang dikarang.

## 2. Cara membuat

1. **Cari referensi.** Ambil gambar atau screenshot dari artikel di internet yang membahas topik yang sama. Referensi boleh dari mana saja — bukan dari artikel arsip sendiri.
2. **Gambar ulang, jangan salin.** Ilustrasi dibuat ulang dari referensi (digambar sendiri dengan HTML + CSS, atau dibuat sebagai gambar baru). Berkas gambar artikel sumber **tidak** disalin.
3. **Kolom dibiarkan kosong.** Kolom formulir dan isian di ilustrasi dibiarkan kosong — tanpa contoh data karangan. Tidak ada nominal bonus, kode promo, atau angka yang tidak terverifikasi.
4. **Yang belum terverifikasi tidak dimasukkan.** Elemen yang label atau isinya belum bisa dipastikan (mis. langkah lanjutan formulir, tombol kirim, logo) tidak digambar — cukup tampil sebagai tab atau bagian non-aktif, atau tidak ditampilkan sama sekali.
5. **Verifikasi ke sumber resmi bila bisa.** Data yang diminta, urutan kolom, dan teks tombol dicek ke sumber resmi (mis. halaman bantuan penyedia layanan) dan minimal satu panduan independen lain. Bila sumber resmi tidak bisa diakses, ilustrasi hanya memuat elemen yang disepakati dua panduan atau lebih.
6. **Klaim artikel sumber tidak disalin.** Isi ilustrasi menggambarkan layar, bukan menyalin klaim atau kalimat artikel referensi.

## 3. Format dan tampilan

- **Format:** HTML mandiri (HTML + CSS saja, tanpa JavaScript berat) atau gambar WebP. HTML diutamakan untuk tiruan layar: teks tetap tajam dan terbaca di HP.
- **Label:** strip "Ilustrasi" tampil jelas di atas gambar.
- **Caption:** satu kalimat yang menjelaskan apa yang ditunjukkan ilustrasi. Caption tidak menyebut sumber.
- **Ukuran:** gambar WebP di bawah 100 KB. HTML mandiri tidak dibatasi ukuran berkas, tetapi harus ringan.
- **Keterbacaan:** teks terbaca di lebar 360 px (HP) maupun desktop, tanpa overflow horizontal.

## 4. Checklist sebelum dipakai

- [ ] Label "Ilustrasi" tampil jelas.
- [ ] Tidak ada nama sumber referensi di ilustrasi maupun caption.
- [ ] Tidak ada kata "bukan tangkapan layar" atau "bukan screenshot".
- [ ] Semua teks dan angka di dalam ilustrasi terverifikasi (sumbernya tercatat di catatan kerja).
- [ ] Kolom isian kosong — tanpa data karangan.
- [ ] Elemen yang belum terverifikasi tidak digambar.
- [ ] Render diperiksa di 360 px dan desktop — tanpa overflow, semua teks terbaca.
- [ ] Catatan kerja menyimpan: referensi yang dipakai, elemen yang terverifikasi + sumbernya, dan elemen yang sengaja tidak dimasukkan beserta alasannya.

## 5. Catatan

- Aturan ini lahir dari masalah nyata: tim kesulitan membuat screenshot pendukung (browser cloud tidak bisa menyimpan screenshot sebagai berkas gambar; sesi browser server sering mati; tidak ada bank tangkapan). Ilustrasi menyelesaikan masalah itu tanpa menurunkan kejujuran — pembaca selalu tahu itu ilustrasi, dan isinya selalu fakta.
- Bila suatu hari screenshot asli tersedia dan memang membuktikan sesuatu yang ilustrasi tidak bisa buktikan, screenshot itu boleh dipakai — dengan label yang jujur tentang apa gambar itu.
