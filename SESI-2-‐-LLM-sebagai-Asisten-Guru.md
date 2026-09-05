# SESI 2 - LLM sebagai Asisten Guru

## Tujuan Sesi

Setelah mengikuti sesi ini, peserta diharapkan dapat:

- Memahami konsep LLM secara sederhana.
- Mengenali pekerjaan guru yang dapat dibantu oleh LLM.
- Menulis prompt yang lebih jelas dan terarah.
- Menggunakan LLM untuk membuat draft materi, aktivitas, assessment, dan administrasi.
- Memeriksa, menyesuaikan, dan memvalidasi hasil LLM sebelum digunakan.

## Pengantar: LLM sebagai Asisten Guru

**Large Language Model (LLM)** adalah teknologi yang dapat memahami instruksi berbasis bahasa dan menghasilkan teks. Contoh LLM yang mungkin digunakan sehari-hari adalah ChatGPT.

Dalam konteks pendidikan, LLM sebaiknya dipandang sebagai **asisten guru**, bukan pengganti guru. LLM dapat membantu mengembangkan ide, membuat draft, dan menyajikan beberapa pilihan. Namun, guru tetap menjadi pihak yang memahami kondisi siswa, menentukan tujuan pembelajaran, dan mengambil keputusan pedagogis.

Satu informasi sederhana dari guru dapat dikembangkan menjadi berbagai kebutuhan pembelajaran:

```text
Saya mengajar IPA kelas 7 tentang ekosistem.
```

Dari informasi tersebut, LLM dapat membantu membuat:

- Materi dengan bahasa yang sesuai usia siswa.
- Aktivitas kelompok di kelas.
- Soal pilihan ganda, essay, atau HOTS.
- Rubrik penilaian.
- Rangkuman dan bahan remedial.
- Pengumuman atau laporan kegiatan.

### Analogi Sederhana

LLM dapat dianalogikan seperti **rekan kerja yang cepat memberikan draf dan ide**. Rekan kerja tersebut dapat membantu menyiapkan bahan, tetapi guru tetap perlu membaca, memperbaiki, dan memastikan hasilnya sesuai dengan tujuan serta kondisi kelas.

> LLM membantu mempercepat proses menyiapkan pembelajaran. Guru tetap menentukan arah dan kualitas pembelajaran.

---

## 2.1 Perencanaan Pembelajaran

### Membuat Lesson Plan atau Rancangan Pembelajaran

LLM dapat membantu guru menyusun rancangan awal pembelajaran, seperti tujuan, kegiatan pembuka, kegiatan inti, penutup, serta assessment. Guru dapat memberikan informasi mengenai mata pelajaran, kelas, topik, durasi, dan fasilitas yang tersedia.

**Contoh penerapan:**

Guru ingin membuat rancangan pembelajaran IPA kelas 7 tentang ekosistem untuk satu pertemuan selama 40 menit.

**Contoh prompt:**

```text
Saya mengajar IPA kelas 7 dengan topik ekosistem.
Buatkan rancangan pembelajaran untuk satu pertemuan selama 40 menit.
Rancangan harus berisi tujuan pembelajaran, kegiatan pembuka, kegiatan inti,
kegiatan penutup, dan assessment singkat.
Gunakan bahasa yang praktis dan sesuaikan dengan kondisi kelas biasa.
```

**Contoh hasil yang mungkin diberikan:**

| Tahap | Kegiatan | Durasi |
|---|---|---:|
| Pembuka | Guru menampilkan gambar kolam dan bertanya tentang makhluk hidup di dalamnya. | 5 menit |
| Inti | Siswa mengelompokkan komponen biotik dan abiotik dalam kelompok kecil. | 25 menit |
| Penutup | Siswa menyampaikan kesimpulan dan mengerjakan tiga pertanyaan singkat. | 10 menit |

Guru tetap perlu menyesuaikan rancangan tersebut dengan jumlah siswa, fasilitas, jadwal, dan kebijakan sekolah.

### Menentukan Aktivitas Pembelajaran

LLM dapat memberikan variasi aktivitas agar pembelajaran tidak hanya berupa ceramah. Guru dapat meminta aktivitas yang melibatkan diskusi, pengamatan, permainan, presentasi, atau pemecahan masalah.

**Contoh prompt:**

```text
Saya mengajar IPA kelas 7 tentang ekosistem.
Berikan 5 aktivitas pembelajaran sederhana yang dapat dilakukan dalam waktu 40 menit.
Aktivitas harus melibatkan siswa secara aktif dan tidak membutuhkan alat yang mahal.
Jelaskan tujuan dan langkah singkat setiap aktivitas.
```

**Contoh penerapan:**

- Siswa mengamati lingkungan sekitar sekolah dan mencatat komponen biotik serta abiotik.
- Siswa membuat rantai makanan menggunakan kartu bergambar.
- Siswa mendiskusikan dampak hilangnya salah satu organisme dalam ekosistem.

### Brainstorming Metode Pembelajaran

LLM dapat digunakan untuk mencari beberapa alternatif metode, terutama ketika guru ingin mencoba pendekatan baru atau menghadapi kelas dengan karakteristik tertentu.

**Contoh prompt:**

```text
Saya mengajar Matematika kelas 8 tentang persamaan linear dua variabel.
Berikan 4 ide metode pembelajaran yang membuat siswa aktif berdiskusi.
Kelas terdiri dari 32 siswa dan tersedia papan tulis serta kertas kerja.
Untuk setiap metode, jelaskan kelebihan, langkah singkat, dan hal yang perlu diperhatikan.
```

Guru dapat memilih satu ide yang paling realistis, lalu meminta LLM mengembangkannya menjadi rancangan yang lebih rinci.

### Membuat Tujuan Pembelajaran

LLM dapat membantu mengubah topik umum menjadi tujuan pembelajaran yang lebih spesifik dan dapat diamati. Guru tetap perlu memastikan tujuan tersebut sesuai kurikulum dan kemampuan siswa.

**Contoh prompt:**

```text
Saya mengajar Bahasa Indonesia kelas 7 dengan topik teks deskripsi.
Buatkan 4 tujuan pembelajaran yang jelas dan dapat diamati.
Gunakan kata kerja yang menunjukkan kemampuan siswa setelah pembelajaran.
Sesuaikan dengan pembelajaran untuk satu pertemuan.
```

**Contoh hasil yang mungkin diberikan:**

- Siswa dapat mengidentifikasi ciri-ciri teks deskripsi.
- Siswa dapat menemukan informasi penting dalam teks deskripsi.
- Siswa dapat menjelaskan penggunaan kata sifat dalam teks.
- Siswa dapat menulis satu paragraf deskripsi tentang lingkungan sekolah.

### Membuat Ide Project

LLM dapat membantu mengembangkan topik menjadi project sederhana. Guru dapat menyebutkan durasi, jumlah anggota kelompok, alat yang tersedia, dan hasil akhir yang diharapkan.

**Contoh prompt:**

```text
Saya mengajar IPS kelas 7 tentang kegiatan ekonomi di lingkungan sekitar.
Berikan 3 ide project kelompok yang dapat diselesaikan dalam waktu dua minggu.
Project harus menggunakan sumber daya yang sederhana, melibatkan pengamatan,
dan menghasilkan presentasi singkat.
Sertakan langkah kerja dan hasil akhir yang diharapkan.
```

---

## 2.2 Pembuatan Materi

LLM dapat membantu guru menyiapkan bahan awal dengan cara:

- Menjelaskan konsep dengan bahasa sederhana.
- Membuat contoh yang dekat dengan kehidupan siswa.
- Menyediakan analogi.
- Membuat rangkuman.
- Menyesuaikan kedalaman materi dengan usia dan tingkat pemahaman siswa.

### Contoh: Konsep Evaporasi

Topik yang sama dapat dijelaskan dengan cara berbeda untuk kelompok usia yang berbeda.

**Untuk siswa SD:**

> Evaporasi adalah perubahan air menjadi uap karena mendapat panas. Contohnya, pakaian basah menjadi kering ketika dijemur.

**Untuk siswa SMP:**

> Evaporasi adalah proses perubahan wujud zat dari cair menjadi gas yang terjadi pada permukaan zat cair. Panas matahari membantu air pada pakaian berubah menjadi uap.

**Untuk siswa SMA:**

> Evaporasi adalah proses penguapan pada permukaan zat cair ketika sebagian molekul memperoleh energi yang cukup untuk lepas dari gaya tarik antarmolekul. Laju evaporasi dipengaruhi oleh suhu, luas permukaan, kelembapan, dan pergerakan udara.

Perbedaannya bukan hanya pada panjang teks, tetapi juga pada kosakata, kedalaman konsep, dan jenis penjelasan yang digunakan.

**Contoh prompt praktis:**

```text
Saya mengajar IPA dengan topik evaporasi.
Jelaskan konsep tersebut dalam tiga versi:
1. Untuk siswa SD kelas 5 menggunakan bahasa sederhana dan contoh sehari-hari.
2. Untuk siswa SMP kelas 8 dengan penjelasan konsep dan satu percobaan sederhana.
3. Untuk siswa SMA kelas 10 dengan istilah ilmiah yang tepat dan faktor-faktor yang memengaruhi.
Tunjukkan perbedaan tingkat kedalaman setiap versi.
```

### Membuat Analogi dan Contoh

```text
Saya mengajar Informatika kelas 7 tentang algoritma.
Jelaskan algoritma menggunakan dua analogi dari kehidupan sehari-hari.
Berikan juga satu contoh langkah-langkah algoritma untuk membuat teh manis.
Gunakan bahasa yang mudah dipahami siswa.
```

### Membuat Rangkuman

```text
Berikut materi tentang siklus air:

[tempel materi]

Buatkan rangkuman maksimal 150 kata untuk siswa kelas 6.
Gunakan subjudul dan bullet point.
Pastikan istilah penting tetap dijelaskan.
```

Guru perlu membandingkan rangkuman dengan materi sumber agar tidak ada konsep penting yang hilang atau berubah makna.

---

## 2.3 Pembuatan Assessment

LLM dapat membantu membuat berbagai bentuk assessment, antara lain:

- Soal pilihan ganda.
- Soal essay.
- Studi kasus.
- Soal HOTS.
- Rubrik penilaian.

Agar hasilnya lebih sesuai, berikan konteks berikut:

- Mata pelajaran.
- Kelas atau jenjang siswa.
- Topik.
- Tingkat kesulitan.
- Jumlah soal.
- Tujuan pembelajaran.
- Bentuk jawaban dan format keluaran.

### Prompt yang Terlalu Umum dan Prompt yang Lebih Baik

**Prompt terlalu umum:**

```text
Buatkan soal tentang ekosistem.
```

Prompt ini belum menjelaskan untuk kelas berapa, berapa jumlah soal, tingkat kesulitannya, atau kemampuan apa yang ingin diukur. Hasilnya dapat terlalu mudah, terlalu sulit, atau tidak sesuai tujuan pembelajaran.

**Prompt yang lebih baik:**

```text
Saya mengajar IPA kelas 7 dengan materi ekosistem.
Buatkan 5 soal pilihan ganda dengan tingkat kesulitan sedang.
Soal harus mengukur pemahaman mengenai hubungan antara komponen biotik dan abiotik.
Setiap soal memiliki 4 pilihan jawaban.
Sertakan kunci jawaban dan alasan singkat untuk setiap jawaban.
Gunakan situasi yang dekat dengan kehidupan sehari-hari siswa.
```

Prompt kedua lebih baik karena memberikan konteks, tugas, kriteria, dan format output secara jelas.

### Membuat Soal HOTS

```text
Saya mengajar IPA kelas 7 tentang ekosistem.
Buatkan 2 soal HOTS berbentuk studi kasus.
Gunakan kasus tentang pencemaran sungai di dekat permukiman.
Soal harus meminta siswa menganalisis hubungan sebab-akibat dan mengusulkan solusi.
Sertakan indikator kemampuan yang diukur dan contoh jawaban ideal.
```

### Membuat Soal Essay

```text
Buatkan 3 soal essay untuk siswa kelas 8 pada topik sistem pernapasan manusia.
Soal harus memiliki tingkat kesulitan bertahap: mudah, sedang, dan sulit.
Sertakan poin-poin jawaban yang diharapkan dan alokasi skor untuk setiap soal.
```

### Membuat Rubrik Penilaian Sederhana

```text
Buatkan rubrik penilaian untuk presentasi kelompok IPA kelas 7 tentang ekosistem.
Gunakan 4 kriteria: ketepatan konsep, penggunaan data, kerja sama kelompok,
dan kemampuan presentasi.
Gunakan 4 tingkat skor: 4 sangat baik, 3 baik, 2 cukup, dan 1 perlu bimbingan.
Tampilkan dalam bentuk tabel dengan deskripsi yang mudah dipahami guru.
```

Contoh struktur rubrik:

| Kriteria | 4 - Sangat Baik | 3 - Baik | 2 - Cukup | 1 - Perlu Bimbingan |
|---|---|---|---|---|
| Ketepatan konsep | Semua konsep tepat dan dijelaskan dengan jelas. | Hampir semua konsep tepat. | Ada beberapa konsep yang kurang tepat. | Banyak konsep belum dipahami. |
| Kerja sama | Semua anggota berperan aktif. | Sebagian besar anggota berperan. | Peran anggota belum merata. | Hanya satu atau dua anggota yang bekerja. |

Guru tetap perlu memeriksa apakah indikator, kriteria, dan bobot penilaian benar-benar sesuai dengan kegiatan yang dilakukan siswa.

---

## 2.4 Administrasi Guru

LLM dapat membantu menyusun **draft awal** untuk pekerjaan administratif. Guru tidak harus selalu memulai dari halaman kosong, tetapi hasilnya tetap perlu diperiksa sebelum dikirim atau digunakan.

### Membuat Pengumuman

```text
Buatkan pengumuman kepada orang tua siswa mengenai kegiatan kerja bakti sekolah pada hari Sabtu.
Gunakan bahasa yang formal tetapi tetap ramah.
Sertakan waktu, tempat, perlengkapan yang perlu dibawa, dan imbauan untuk hadir tepat waktu.
Gunakan format yang singkat dan mudah dibaca.
```

### Membuat Surat

```text
Buatkan draft surat undangan untuk orang tua siswa kelas 7 dalam rangka pertemuan
evaluasi belajar tengah semester.
Gunakan bahasa formal, sopan, dan jelas.
Sediakan bagian yang dapat diisi untuk tanggal, waktu, tempat, dan nama wali kelas.
```

### Membuat Email

```text
Buatkan email kepada kepala sekolah untuk mengajukan penggunaan laboratorium IPA
untuk kegiatan praktikum kelas 8.
Jelaskan tujuan kegiatan, tanggal yang diusulkan, dan kebutuhan utama.
Gunakan bahasa formal dan ringkas.
```

### Membuat Ringkasan Rapat

```text
Berikut adalah catatan hasil rapat guru:

[tempel catatan]

Buatkan ringkasan rapat yang terdiri dari:
1. Topik yang dibahas
2. Keputusan
3. Tindak lanjut
4. Penanggung jawab
5. Tenggat waktu, jika disebutkan
Jika ada informasi yang tidak tersedia, tandai dengan "belum ditentukan".
```

### Membuat Laporan Kegiatan

```text
Buatkan draft laporan kegiatan literasi sekolah berdasarkan informasi berikut:
- Nama kegiatan: Pekan Membaca
- Peserta: Siswa kelas 7 dan 8
- Waktu: 12-16 Agustus
- Kegiatan: membaca 15 menit, berbagi ringkasan buku, dan pameran karya
- Hasil: siswa mengumpulkan 120 ringkasan buku

Susun laporan dengan bagian latar belakang, tujuan, pelaksanaan, hasil, kendala,
dan rekomendasi. Jangan menambahkan fakta yang tidak diberikan.
```

---

## 2.5 Personalisasi Pembelajaran

Satu materi dapat dikembangkan menjadi beberapa tingkat kesulitan. Hal ini membantu guru menyiapkan bahan yang lebih sesuai untuk siswa yang membutuhkan dukungan maupun tantangan tambahan.

### Versi Remedial

Ditujukan untuk siswa yang masih kesulitan memahami materi.

Karakteristik:

- Bahasa lebih sederhana.
- Penjelasan lebih bertahap.
- Lebih banyak contoh.
- Soal lebih mendasar.

### Versi Reguler

Ditujukan untuk mayoritas siswa. Materi diberikan sesuai tujuan pembelajaran dan tingkat kelas, dengan latihan yang cukup untuk memastikan pemahaman.

### Versi Pengayaan

Ditujukan untuk siswa yang sudah memahami materi dasar dan membutuhkan tantangan tambahan.

Karakteristik:

- Analisis lebih mendalam.
- Studi kasus.
- Pertanyaan terbuka.
- Soal HOTS.
- Project tambahan.

### Contoh Topik: IPA Kelas 7 - Ekosistem

| Versi | Contoh materi atau aktivitas |
|---|---|
| Remedial | Siswa mencocokkan gambar tumbuhan, hewan, air, tanah, dan cahaya matahari dengan kategori biotik atau abiotik. Guru memberi contoh satu per satu. |
| Reguler | Siswa mengamati lingkungan sekolah, mencatat komponen biotik dan abiotik, lalu menjelaskan hubungan sederhana di antara komponen tersebut. |
| Pengayaan | Siswa menganalisis studi kasus berkurangnya ikan di sungai akibat pencemaran dan menyusun rekomendasi pemulihan ekosistem berdasarkan sebab-akibat. |

**Contoh prompt untuk menghasilkan ketiga versi sekaligus:**

```text
Saya mengajar IPA kelas 7 tentang ekosistem.
Buatkan tiga versi materi dan aktivitas dengan tujuan memahami hubungan antara
komponen biotik dan abiotik:

1. Versi remedial untuk siswa yang masih kesulitan.
2. Versi reguler untuk mayoritas siswa.
3. Versi pengayaan untuk siswa yang sudah menguasai konsep dasar.

Untuk setiap versi, sertakan penjelasan singkat, aktivitas, dan dua pertanyaan evaluasi.
Gunakan bahasa yang sesuai dengan tingkat kesulitannya.
```

Guru tidak harus menggunakan hasil tersebut persis seperti yang diberikan. Hasil dapat dijadikan bahan awal, lalu disesuaikan dengan kebutuhan tiap kelompok siswa.

---

## Demo Singkat: Dari Satu Informasi Menjadi Bahan Pembelajaran

Bagian ini dapat digunakan sebagai praktik langsung bersama peserta.

Informasi awal:

```text
Saya mengajar IPA kelas 7 tentang ekosistem.
```

Prompt tersebut masih sangat umum. Mari kita kembangkan melalui percakapan bertahap.

### Tahap 1 - Membuat Materi

**Prompt:**

```text
Saya mengajar IPA kelas 7 tentang ekosistem.
Buatkan materi pengantar selama 10 menit yang menjelaskan pengertian ekosistem,
komponen biotik, komponen abiotik, dan satu contoh ekosistem di sekitar siswa.
Gunakan bahasa sederhana dan sertakan tiga pertanyaan pemantik.
```

**Contoh output singkat:**

> Ekosistem adalah hubungan antara makhluk hidup dan lingkungan tidak hidup di suatu tempat. Komponen biotik meliputi manusia, hewan, dan tumbuhan. Komponen abiotik meliputi air, tanah, cahaya, dan udara. Contoh ekosistem di sekitar kita adalah kolam sekolah.

### Tahap 2 - Membuat Aktivitas

Lanjutkan percakapan yang sama dengan instruksi berikut:

```text
Dari materi tersebut, sekarang buatkan aktivitas kelompok selama 30 menit.
Aktivitas dilakukan di lingkungan sekolah, tidak membutuhkan internet,
dan menghasilkan tabel pengamatan sederhana.
Sertakan langkah kerja dan pertanyaan diskusi.
```

**Contoh output singkat:**

1. Kelompok memilih satu area di sekolah.
2. Siswa mencatat minimal lima komponen biotik dan lima komponen abiotik.
3. Siswa menggambar satu hubungan antara komponen tersebut.
4. Kelompok mendiskusikan apa yang mungkin terjadi jika salah satu komponen berubah.

### Tahap 3 - Membuat Soal

```text
Sekarang buatkan 5 soal untuk mengecek pemahaman siswa setelah aktivitas tersebut.
Gunakan 3 soal pilihan ganda dan 2 soal uraian singkat.
Soal harus mengukur kemampuan mengidentifikasi komponen dan menjelaskan hubungan
antara komponen biotik dan abiotik. Sertakan kunci jawaban.
```

**Contoh output singkat:**

> Manakah yang termasuk komponen abiotik dalam ekosistem taman?
>
> A. Rumput  B. Cacing  C. Cahaya matahari  D. Burung
>
> Kunci: C. Cahaya matahari.

### Tahap 4 - Membuat Rubrik

```text
Buatkan rubrik sederhana untuk menilai aktivitas kelompok tadi.
Gunakan kriteria ketepatan pengamatan, penjelasan hubungan antarkomponen,
kerja sama, dan penyajian hasil.
Gunakan skala 1 sampai 4 dan tampilkan dalam bentuk tabel.
```

**Contoh output singkat:**

| Kriteria | 4 | 3 | 2 | 1 |
|---|---|---|---|---|
| Ketepatan pengamatan | Data lengkap dan tepat. | Data cukup lengkap dengan sedikit kesalahan. | Data masih terbatas. | Data tidak sesuai tugas. |
| Kerja sama | Semua anggota berperan aktif. | Sebagian besar anggota berperan. | Peran belum merata. | Kerja sama belum terlihat. |

### Manfaat Percakapan Bertahap

Guru tidak perlu membuat prompt baru dari nol setiap kali. Dengan melanjutkan percakapan sebelumnya, konteks topik dan jenjang siswa sudah tersedia. Guru cukup memberikan instruksi berikutnya, misalnya meminta aktivitas, soal, atau rubrik dari materi yang telah dibuat.

Namun, konteks dari percakapan tetap perlu diperiksa. Jika percakapan sudah terlalu panjang atau topik berubah, guru dapat mengulangi informasi penting agar hasilnya tetap terarah.

---

## Cara Memberikan Instruksi yang Baik kepada LLM

Formula sederhana yang dapat digunakan adalah:

> **Konteks + Tugas + Kriteria + Format Output**

### 1. Konteks

Jelaskan latar belakang yang perlu diketahui LLM, misalnya mata pelajaran, kelas, topik, jumlah siswa, durasi, atau fasilitas.

### 2. Tugas

Jelaskan apa yang ingin dibuat, misalnya materi, aktivitas, soal, pengumuman, atau rubrik.

### 3. Kriteria

Jelaskan syarat atau batasan, misalnya tingkat kesulitan, durasi, bahasa, jumlah soal, dan alat yang boleh digunakan.

### 4. Format Output

Jelaskan bentuk jawaban yang diinginkan, misalnya tabel, bullet point, langkah-langkah, atau code block.

### Contoh Lengkap

```text
Konteks:
Saya mengajar IPA kelas 7 tentang ekosistem.

Tugas:
Buatkan aktivitas pembelajaran.

Kriteria:
Durasi 30 menit, dilakukan berkelompok, tidak membutuhkan internet,
dan menggunakan benda yang mudah ditemukan di sekolah.

Format:
Berikan dalam bentuk tabel berisi nama aktivitas, langkah pelaksanaan,
alat yang dibutuhkan, dan tujuan aktivitas.
```

Atau dapat digabung menjadi satu prompt:

```text
Saya mengajar IPA kelas 7 tentang ekosistem. Buatkan aktivitas pembelajaran
selama 30 menit yang dilakukan berkelompok, tidak membutuhkan internet,
dan menggunakan benda yang mudah ditemukan di sekolah. Berikan dalam bentuk tabel
berisi nama aktivitas, langkah pelaksanaan, alat yang dibutuhkan, dan tujuan aktivitas.
```

### Contoh 1: Matematika

```text
Saya mengajar Matematika kelas 6 tentang pecahan.
Buatkan 8 soal cerita tingkat sedang yang berkaitan dengan kegiatan memasak.
Soal harus mengukur penjumlahan dan pengurangan pecahan berpenyebut berbeda.
Sertakan langkah penyelesaian dan kunci jawaban dalam tabel.
```

### Contoh 2: Bahasa Indonesia

```text
Saya mengajar Bahasa Indonesia kelas 8 tentang teks persuasi.
Buatkan aktivitas berpasangan selama 25 menit.
Siswa harus menganalisis contoh teks dan menemukan pendapat, alasan, serta ajakan.
Gunakan topik yang dekat dengan kehidupan remaja dan tampilkan langkah kegiatan
serta hasil yang diharapkan dalam bentuk bullet point.
```

### Contoh 3: Sejarah

```text
Saya mengajar Sejarah kelas 11 tentang pergerakan nasional Indonesia.
Buatkan tiga ide diskusi berbasis sumber sejarah untuk 36 siswa.
Setiap ide harus dapat dilakukan dalam 45 menit, membagi siswa dalam kelompok,
dan diakhiri dengan presentasi singkat. Sertakan pertanyaan pemantik dan kriteria
penilaian diskusi.
```

---

## Hal yang Perlu Diperhatikan

LLM dapat membantu pekerjaan guru, tetapi penggunaannya tetap memerlukan pertimbangan profesional.

- **Jawaban LLM dapat salah atau tidak akurat.** LLM dapat menghasilkan informasi yang terdengar meyakinkan tetapi keliru.
- **Verifikasi isi materi.** Bandingkan fakta, istilah, rumus, tanggal, dan sumber dengan buku atau referensi tepercaya.
- **Periksa soal sebelum digunakan.** Pastikan tidak ada kunci jawaban yang salah, pilihan yang ambigu, atau tingkat kesulitan yang tidak sesuai.
- **Sesuaikan dengan kondisi siswa.** Pertimbangkan kemampuan membaca, bahasa, budaya, fasilitas, dan kebutuhan khusus siswa.
- **Jangan memasukkan data sensitif.** Hindari memasukkan nama lengkap, nilai, alamat, nomor identitas, atau informasi pribadi siswa.
- **Jaga kerahasiaan dokumen sekolah.** Pastikan dokumen yang ditempelkan ke LLM tidak mengandung informasi rahasia.
- **Perhatikan bias dan kesesuaian bahasa.** Periksa apakah contoh atau pilihan kata sesuai dengan konteks sekolah dan tidak mengandung stereotip.
- **Keputusan akhir tetap pada guru.** LLM memberikan saran dan draft; guru yang menentukan apakah hasil tersebut layak digunakan.

Cara yang aman dan praktis adalah menggunakan LLM untuk membuat **draf awal**, kemudian melakukan proses berikut:

1. Membaca seluruh hasil.
2. Memeriksa kebenaran informasi.
3. Menyesuaikan dengan tujuan dan kondisi kelas.
4. Menguji kejelasan instruksi dan soal.
5. Menggunakan hasil yang sudah divalidasi.

---

## Penutup

> **LLM paling bermanfaat ketika digunakan sebagai partner untuk brainstorming, membuat draft, dan mengembangkan ide, sementara guru tetap menentukan tujuan, konteks, dan keputusan akhir pembelajaran.**

### Takeaway Utama

- LLM dapat membantu guru menghemat waktu dalam menyiapkan berbagai bahan pembelajaran.
- Hasil LLM akan lebih sesuai jika guru memberikan konteks dan instruksi yang jelas.
- Satu topik dapat dikembangkan menjadi materi, aktivitas, soal, dan rubrik melalui percakapan bertahap.
- Materi dapat disesuaikan untuk versi remedial, reguler, dan pengayaan.
- Guru tetap perlu memeriksa, menyesuaikan, dan memvalidasi setiap hasil sebelum digunakan.

### Latihan Penutup

Pilih satu topik yang sedang diajarkan, lalu buat prompt menggunakan formula:

```text
Konteks + Tugas + Kriteria + Format Output
```

Setelah mendapatkan hasil, tanyakan kepada diri sendiri:

- Apakah hasilnya sesuai dengan tujuan pembelajaran?
- Apakah bahasanya sesuai dengan siswa saya?
- Apakah informasinya benar?
- Bagian mana yang perlu diperbaiki atau disesuaikan?
