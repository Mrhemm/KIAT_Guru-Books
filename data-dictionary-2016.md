# Data Dictionary: KIAT Guru Impact Evaluation 2016 Baseline Survey

**Reference ID**: IDN_2016_KIAT-GURU-BL_v01-ID_M  
**DOI**: https://doi.org/10.48529/dsrx-n904  
**Producer(s)**: Arya Gaduh, Menno Pradhan, Jan Priebe, Dewi Susanti, Social Sustainability and Inclusion (SEAS2) Unit  
**Source**: [World Bank Microdata Library - Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4341/data-dictionary)

---

## Overview

This document provides a comprehensive data dictionary for all variables in the KIAT Guru Impact Evaluation 2016 Baseline Survey dataset. The survey was conducted in Indonesia in 2016-2017 as the baseline evaluation of the KIAT Guru program.

**Note**: Detailed variable descriptions for each file can be accessed by clicking on individual file links in the [World Bank Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4341/data-dictionary). This document provides the file structure and metadata. Variable-level details should be added from the individual file pages.

### Abstract
The study aims to evaluate the impacts of three interventions which linked a community-based monitoring scheme with a government allowance specifically received by teachers working in remote schools in Indonesia. The program was launched by the Ministry of Education and Culture (MoEC) and the National Team for the Acceleration of Poverty Reduction (TNP2K) and was developed in collaboration with the World Bank with a total budget of US$6,335,000. The program aims to increase the presence and service quality of primary school teachers in remote areas in Indonesia. Since 2016, the program targets 270 primary schools spread in 235 remote villages in 5 districts.

### Unit of Analysis
Child/student, Parents, Teachers, School Principals, School Committee, Village head, User Committee

### Book Categories
a. Parents/guardians of students: characteristics of place of residence and household assets/property, views on well-being, the sampled child's education at school and at home, the sampled child's work history, the role of parents/guardians in education at home, expenditures for the sampled child's schooling, parents'/guardians' participation in school activities, parents'/guardians' evaluation of and satisfaction with the school's general conditions, parents'/guardians' knowledge about the school, communication between parents/guardians and the school, parents'/guardians' perceptions and expectations of the school and of education in general, their relationship with the School Committee and the Service User Group (KPL), the household's participation in the community, and the social capital owned by the household.

b. Teachers: teachers' socio-demographic characteristics, teacher potential development, teaching and learning activities, teacher attendance, coordination between the principal, teachers, and parents, cooperation between the school and the School Committee, relationship with the Service User Group (KPL), monitoring and evaluation by the principal of teacher performance, and teacher salary/income.

c. School principals: socio-demographic characteristics of the principal, the principal's training and teaching experience, school management and operations, and the relationship between the school, the community, and students' parents.

d. School Committee: identity of the School Committee (its formation and management), assessment of school conditions, coordination with the school and students' parents, the school budget and activity plans (RAPBS/RKAS), the roles of the School Committee (supporting, controlling, and mediating), its relationship with the principal and the Service User Group (KPL), and respondents' knowledge about BOS (School Operational Assistance) funds.

e. Village heads: information on administrative areas under the village/urban ward, population information, information on agricultural crops in the village, information on village security, information on village infrastructure and communications, information on education in the village including the involvement of the village government in the KIAT Guru program, as well as information on village finances.

f. Service User Group (KPL): the establishment, membership, and role of the KPL, as well as its coordination and relationships with various parties (including the school, the Education Office, and the community), and its role in supervising and improving teacher performance and accountability.

---

## Data Files by Module

### Module A: [Module A Description]

#### a_cov.dta
- **Description**: Survey Data: Module A, Section Cover
- **Cases**: 235
- **Variables**: 40
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: Wilcah — string
  - `acov02a1`: Code Pewawancara — string
  - `acov02b1`: Code Editor — string
  - `acov02c1`: Code Supervisor — string
  - `atk`: Total Kunjungan — numeric
  - `acov03a_1`: Tanggal Kunjungan 1 — numeric
  - `acov03b_1`: Bulan Kunjungan 1 — numeric
  - `acov03c_1`: Tahun Kunjungan 1 — numeric
  - `acov04a_1`: Jam mulai kunjungan 1 — numeric
  - `acov04b_1`: Menit mulai kunjungan 1 — numeric
  - `acov04c_1`: Jam selesai kunjungan 1 — numeric
  - `acov04d_1`: Menit selesai kunjungan 1 — numeric
  - `acov05_1`: Hasil kunjungan 1 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `acov06_1`: Alasan untuk COV05=3 kunjungan 1 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu, 9. Missing)
  - `acov03a_2`: Tanggal Kunjungan 2 — numeric
  - `acov03b_2`: Bulan Kunjungan 2 — numeric
  - `acov03c_2`: Tahun Kunjungan 2 — numeric
  - `acov04a_2`: Jam mulai kunjungan 2 — numeric
  - `acov04b_2`: Menit mulai kunjungan 2 — numeric
  - `acov04c_2`: Jam selesai kunjungan 2 — numeric
  - `acov04d_2`: Menit selesai kunjungan 2 — numeric
  - `acov05_2`: Hasil kunjungan 2 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `acov06_2`: Alasan untuk COV05=3 kunjungan 2 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu, 9. Missing)
  - `acov03a_3`: Tanggal Kunjungan 3 — numeric
  - `acov03b_3`: Bulan Kunjungan 3 — numeric
  - `acov03c_3`: Tahun Kunjungan 3 — numeric
  - `acov04a_3`: Jam mulai kunjungan 3 — numeric
  - `acov04b_3`: Menit mulai kunjungan 3 — numeric
  - `acov04c_3`: Jam selesai kunjungan 3 — numeric
  - `acov04d_3`: Menit selesai kunjungan 3 — numeric
  - `acov05_3`: Hasil kunjungan 3 — categorical (1. Selesai)
  - `acov06_3`: Alasan untuk COV05=3 kunjungan 3 — categorical (no labels)
  - `acov06c`: Consent respondent — categorical (1.Ya, 3.Tidak)
  - `acov07a`: Observasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `acov07b`: Verifikasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `acov08`: Pemeriksaan oleh Supervisor — categorical (1. Diperiksa Tanpa Kesalahan, 2. Diperiksa dan dikoreksi, 3. Tidak diperiksa,__ )
  - `acov08_ot`: Lainnya,___ — string
  - `acov09`: Pemeriksaan oleh Editor — categorical (1. Data dientri, tanpa kesalahan, 2. Data dientri dan dikoreksi)
  - `acov09_ot`: Lainnya,___ — string

#### a_cp.dta
- **Description**: Survey Data: Module A, Section CP part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: Wilcah — string
  - `anote1`: Interview note — string
  - `anote2`: Interview note — string
  - `anote3`: Interview note — string
  - `anote4`: Interview note — string
  - `anote5`: Interview note — string
  - `anote6`: Interview note — string
  - `anote7`: Interview note — string
  - `anote8`: Interview note — string
  - `anote9`: Interview note — string
  - `anote10`: Interview note — string
  - `anote11`: Interview note — string
  - `anote12`: Interview note — string
  - `anote13`: Interview note — string
  - `anote14`: Interview note — string
  - `anote15`: Interview note — string

#### a_cp0.dta
- **Description**: Survey Data: Module A, Section CP part 2
- **Cases**: 235
- **Variables**: 9
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: Wilcah — string
  - `acp01`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara? — categorical (1.Indonesia)
  - `acp01oth`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara?#others — string
  - `acp02`: Bahasa lain apa yang digunakan? — string
  - `acp02oth`: Bahasa lain apa yang digunakan?#others — string
  - `acp03`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangsung — string
  - `acp03oth`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangsung?#others — string
  - `acp04`: Bagaimana penilaian enumerator terhadap ketepatan jawaban responden? — categorical (1.Sangat baik, 2.Baik, 3.Tidak baik)

#### a_ik01.dta
- **Description**: Survey Data: Module A, Section IK part 1
- **Cases**: 1175
- **Variables**: 7
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `aik01type`: Jenis sarana listrik telekomunikasi — string
  - `aik01`: Apakah di desa ini terdapat sarana [ — categorical (1.Ya, 3.Tidak ada)
  - `aik02`: Berapa persentase keluarga yang menggunakan jenis sarana [ — numeric
  - `aik03`: Bagaimana jaringan / sinyal jenis sarana [ — categorical (1.Tidak lancar/Lemah, 3.Lancar)
  - `aik04`: Nama operator / pengelola jenis sarana — string

#### a_ik05.dta
- **Description**: Survey Data: Module A, Section IK part 2
- **Cases**: 235
- **Variables**: 5
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `aik05`: Apakah ada Base Transceiver Station (BTS) atau menara telepon seluler di desa ini — categorical (1.Ya, 3.Tidak ada, 9.Missing)
  - `aik06`: Bahan bakar yang digunakan oleh sebagian besar keluarga di desa ini untuk memasak — categorical (2.LPG, 3.Minyak tanah, 4.Kayu bakar, 9.Missing)
  - `aik06oth`: Bahan bakar yang digunakan oleh sebagian besar keluarga di desa ini untuk memasak#others — string

#### a_ik07.dta
- **Description**: Survey Data: Module A, Section IK part 3
- **Cases**: 2820
- **Variables**: 10
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `aik07type`: Jenis kantor layanan publik — string
  - `aik07`: Berapa jarak dari Kantor Kepala Desa ke [...] terdekat? — numeric
  - `aik08dy`: Berapa lama waktu tempuh dari Kantor Kepala Desa ke [...] terdekat?#dalam hari — numeric
  - `aik08hr`: Berapa lama waktu tempuh dari Kantor Kepala Desa ke [...] terdekat?#dalam jam — numeric
  - `aik08mnt`: Berapa lama waktu tempuh dari Kantor Kepala Desa ke [...] terdekat?#dalam menit — numeric
  - `aik09`: Jenis angkutan apa yang sering digunakan untuk perjalanan dari Kantor Kepala Desa — string
  - `aik09oth`: Jenis angkutan apa yang sering digunakan untuk perjalanan dari Kantor Kepala Desa?#others — string
  - `aik07tyoth`: Jenis kantor layanan publik lainnya — string

#### a_ikd.dta
- **Description**: Survey Data: Module A, Section IKD
- **Cases**: 235
- **Variables**: 22
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `aikd02`: Apa jabatan Ibu/Bapak di desa ini? — categorical (1.Kepala desa, 2.PJS SK resmi, 3.Sekretaris desa, 4.Kepala urusan, 5.Lainnya)
  - `aikd02oth`: Apa jabatan Ibu/Bapak di desa ini?#others — string
  - `aikd03`: Apakah posisi kepala desa saat ini sedang lowong/kosong? — categorical (1.Ya,posisi kepala desa kosong, 3.Tidak ,posisi terisi)
  - `aikd04mth`: Sejak kapan posisi tersebut lowong/kosong?#bulan — numeric
  - `aikd04yr`: Sejak kapan posisi tersebut lowong/kosong?#tahun — numeric
  - `aikd05`: INFORMASI SIAPAKAH YANG AKAN RESPONDEN JELASKAN? — categorical (1.Kepala desa, 2.PJS SK resmi, 3.Sekretaris desa, 4.Kepala urusan)
  - `aikd06mth`: Sejak kapan Ibu/Bapak menjabat sebagai [IKD05] di desa ini?#bulan — numeric
  - `aikd06yr`: Sejak kapan Ibu/Bapak menjabat sebagai [IKD05] di desa ini?#tahun — numeric
  - `aikd07`: Jenis kelamin [IKD05]? — categorical (1.Laki-laki, 3.Perempuan)
  - `aikd08x`: Berapa umur Ibu/Bapak?#option — categorical (1.Tahun___)
  - `aikd08`: Berapa umur Ibu/Bapak? — numeric
  - `aikd09`: Apa status perkawinan Ibu/Bapak? — categorical (1.Belum menikah, 2.Menikah)
  - `aikd10`: Pendidikan tertinggi yang ditamatkan Ibu/Bapak? — categorical (3.Tamat SD/Sederajat, 4.SMP/Sederajat, 5.SMU/Sederajat, 6.D1/D2/D3, 7.D4/S1)
  - `aikd11`: Apakah agama yang dianut Ibu/Bapak? — categorical (1.Islam, 2.Kristen, 3.Katholik)
  - `aikd11oth`: Apakah agama yang dianut Ibu/Bapak?#others — string
  - `aikd12`: Nama suku/etnis Ibu/Bapak? — string
  - `aikd13`: Dimana tempat lahir Ibu/Bapak? — categorical (1.Di desa ini, 2.Di desa yang berbeda dalam satu kecamatan, 3.Di kecamatan yang berbeda dalam satu kabupaten, 4.Di kabupaten yang berbeda dalam satu provinsi, 5.Provinsi lain, sebutkan)
  - `aikd14`: Dimana tempat tinggal Ibu/Bapak saat ini? — categorical (1.Di desa ini, 2.Di desa yang berbeda dalam satu kecamatan, 3.Di kecamatan yang berbeda dalam satu kabupaten)
  - `aikd15x`: Sejak kapan Ibu/Bapak mulai tinggal di [IKD14] tersebut?#option — categorical (1.Tahun___, 8.Tidak tahu)
  - `aikd15`: Sejak kapan Ibu/Bapak mulai tinggal di [IKD14] tersebut? — numeric

#### a_kd1.dta
- **Description**: Survey Data: Module A, Section KD part 1
- **Cases**: 1880
- **Variables**: 11
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `akd01type`: Bentuk perkelahian — string
  - `akd01`: Selama satu tahun terakhir, apakah ada kejadian perkelahian massal berupa — categorical (1.Ya, 3.Tidak ada)
  - `akd02`: Selama satu tahun terakhir, berapa jumlah perkelahian massal berupa — numeric
  - `akd03`: Apakah ada korban yang meninggal pada perkelahian massal berupa [ — categorical (3.Tidak ada)
  - `akd04`: Apakah ada korban luka luka pada perkelahian massal berupa [ — categorical (1.Ya, 3.Tidak ada)
  - `akd05`: Apakah ada kerusakan bangunan/kendaraan pada perkelahian massal berupa [ — categorical (1.Ya, 3.Tidak ada)
  - `akd06`: Penyebab Utama terjadinya perkelahian massal berupa [ — categorical (1.Keramaian, 2.Asmara, 3.Olah raga, 7.Dendam lama, 8.Ketidakpuasan atas kebijakan/pelayanan, 9.Penguasaaan SDA, 95.Lainnya)
  - `akd06oth`: Penyebab Utama terjadinya perkelahian massal berupa [ — string
  - `akd01tyoth`: Jenis perkelahian lainnya__________ — string

#### a_kd2.dta
- **Description**: Survey Data: Module A, Section KD part 2
- **Cases**: 705
- **Variables**: 8
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `akd07type`: Jenis sarana keamanan — numeric
  - `akd07`: Apakah di desa ini terdapat sarana keamanan lingkungan (kamling) berupa [ — categorical (1.Ya, 3.Tidak ada)
  - `akd08`: Jarak dari Kantor Kepala Desa ke [ — numeric
  - `akd09dy`: Waktu tempuh dari Kantor Kepala Desa ke [ — numeric
  - `akd09hr`: Waktu tempuh dari Kantor Kepala Desa ke [ — numeric
  - `akd09mnt`: Waktu tempuh dari Kantor Kepala Desa ke [ — numeric

#### a_lk.dta
- **Description**: Survey Data: Module A, Section LK
- **Cases**: 235
- **Variables**: 8
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `alk1cd`: Code Propinsi — numeric
  - `alk2cd`: Code Kabupaten/Kota — numeric
  - `alk3cd`: Code Kecamatan — numeric
  - `alk4cd`: Code Kel/Desa — numeric
  - `alk81`: Telepon — categorical (6. Tidak ada, 9. Missing)
  - `alk92`: hp — categorical (1. Handphone, 6. Tidak ada)

#### a_pd1.dta
- **Description**: Survey Data: Module A, Section PD part 1
- **Cases**: 235
- **Variables**: 27
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apd01a`: Berapa jumlah Satuan Lingkungan Setempat (SLS) terkecil di bawah desa di desa ini — numeric
  - `apd01b`: Berapa jumlah Satuan Lingkungan Setempat (SLS) terkecil di bawah desa di desa ini — numeric
  - `apd01c`: Berapa jumlah Satuan Lingkungan Setempat (SLS) terkecil di bawah desa di desa ini — numeric
  - `apd02a`: Jumlah Penduduk laki-laki — numeric
  - `apd02b`: Jumlah Penduduk Perempuan — numeric
  - `apd02c`: Jumlah KK — numeric
  - `apd02ax`: Sumber data — categorical (1.Dokumen, 3.Perkiraan)
  - `apd02adoc`: Sumber data dokumen:_____ — string
  - `apd02amth`: Bulan sumber data — numeric
  - `apd02ayr`: Tahun sumber data — numeric
  - `apd03x`: Jumlah penduduk usia sekolah #option — string
  - `apd03a`: Jumlah penduduk usia sekolah 4-6 tahun — numeric
  - `apd03b`: Jumlah penduduk usia sekolah 7-12 tahun — numeric
  - `apd03c`: Jumlah penduduk usia sekolah 13-15 tahun — numeric
  - `apd03d`: Jumlah penduduk usia sekolah 16-20 tahun — numeric
  - `apd03ax`: Sumber data — categorical (1.Dokumen, 3.Perkiraan, 8.Tidak tahu, 9.Missing)
  - `apd03adoc`: Sumber data dokumen:_____ — string
  - `apd03amth`: Bulan sumber data — numeric
  - `apd03ayr`: Tahun sumber data — numeric
  - `apd05ax`: Sumber data — categorical (1.Dokumen, 3.Perkiraan)
  - `apd05adoc`: Sumber data dokumen:_____ — string
  - `apd05amth`: Bulan sumber data — numeric
  - `apd05ayr`: Tahun sumber data — numeric

#### a_pd4.dta
- **Description**: Survey Data: Module A, Section PD part 2
- **Cases**: 705
- **Variables**: 5
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apd04type`: Type pendatang — string
  - `apd04`: Dalam 12 bulan terakhir, apakah ada penduduk pendatang yang berasal ... — categorical (1.Ya, 3.Tidak ada)
  - `apd05`: Berapa jumlah penduduk pendatang [ — string
  - `apd05num`: dummy — numeric

#### a_pd6.dta
- **Description**: Survey Data: Module A, Section PD part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apd06type`: Jenis Agama — string
  - `apd06`: PD06  Berapa persentase warga desa yang menganut agama [ — numeric
  - `apd06tyoth`: Agama Lainnya________ — string

#### a_pd7.dta
- **Description**: Survey Data: Module A, Section PD part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apd07type`: Sequence Number — numeric
  - `apd07`: Sebutkan Tiga kelompok suku/etnis terbanyak di desa ini — string
  - `apd08`: Berapa persentase warga desa ini yang berasal dari suku/etnis [ — numeric

#### a_pd9.dta
- **Description**: Survey Data: Module A, Section PD part 5
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apd09type`: Jenis Penyandang disabilitas — string
  - `apd09`: Apakah di desa ini, ada penduduk yang merupakan [...] ? — categorical (1.Ya, 3.Tidak)
  - `apd10`: Berapa banyak jumlah penduduk yang merupakan [ — numeric
  - `apd09tyoth`: Penyandang disabilitas lainnya — string

#### a_pdd01.dta
- **Description**: Survey Data: Module A, Section PDD part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apdd01`: Berapa persen jumlah warga desa yang berumur 16 tahun ke atas yang dapat baca, tulis dan hitung (calistung)? — numeric
  - `apdd06`: DOKUMEN LAPORAN REALISASI PELAKSANAAN ANGGARAN PENDAPATAN DAN BELANJA DESA PERIO — string
  - `apdd07aa`: Jumlah anggaran:Pendapatan asli desa — numeric
  - `apdd07ba`: Jumlah anggaran:Pendapatan asli desa #sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd08axa`: Jumlah realisasi:Pendapatan asli desa #option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd08a1a`: Jumlah realisasi:Pendapatan asli desa — numeric
  - `apdd08a3a`: Jumlah realisasi:Pendapatan asli desa dalam persen — numeric
  - `apdd08ba`: Jumlah realisasi:Pendapatan asli desa #sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd07ab`: Jumlah anggaran:Pendapatan transfer — numeric
  - `apdd07bb`: Jumlah anggaran:Pendapatan transfer #sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd08axb`: Jumlah realisasi:Pendapatan transfer#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd08a1b`: Jumlah anggaran:Pendapatan transfer — numeric
  - `apdd08a3b`: Jumlah anggaran:Pendapatan transfer dalam persen — numeric
  - `apdd08bb`: Jumlah anggaran:Pendapatan transfer #sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd07ac`: Jumlah anggaran:Pendapatan lain-lain — numeric
  - `apdd07bc`: Jumlah anggaran:Pendapatan lain-lain#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd08axc`: Jumlah realisasi:Pendapatan lain-lain#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd08a1c`: Jumlah realisasi:Pendapatan lain-lain — numeric
  - `apdd08a3c`: Jumlah realisasi:Pendapatan lain-lain dalam persen — numeric
  - `apdd08bc`: Jumlah realisasi:Pendapatan lain-lain#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd07ad`: Jumlah anggaran:Jumlah Pendapatan — numeric
  - `apdd07bd`: Jumlah anggaran: Jumlah Pendapatan#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd08axd`: Jumlah realisasi:Jumlah Pendapatan#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd08a1d`: Jumlah realisasi:Jumlah Pendapatan — numeric
  - `apdd08a3d`: Jumlah realisasi:Jumlah Pendapatan dalam persen — numeric
  - `apdd08bd`: Jumlah realisasi:Jumlah Pendapatan#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09aa`: Jumlah anggaran:Belanja Bidang Penyelenggaraan Pemerintahan Desa — numeric
  - `apdd09ba`: Jumlah anggaran:Belanja Bidang Penyelenggaraan Pemerintahan Desa#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axa`: Jumlah realisasi:Belanja Bidang Penyelenggaraan Pemerintahan Desa#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1a`: Jumlah realisasi:Belanja Bidang Penyelenggaraan Pemerintahan Desa — numeric
  - `apdd10a3a`: Jumlah realisasi:Belanja Bidang Penyelenggaraan Pemerintahan Desa dalam persen — numeric
  - `apdd10ba`: Jumlah realisasi:Belanja Bidang Penyelenggaraan Pemerintahan Desa#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09ab`: Jumlah anggaran:Belanja Pelaksanaan Pembangunan Desa — numeric
  - `apdd09bb`: Jumlah anggaran:Belanja Pelaksanaan Pembangunan Desa#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axb`: Jumlah realisasi:Belanja Pelaksanaan Pembangunan Desa#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1b`: Jumlah realisasi:Belanja Pelaksanaan Pembangunan Desa — numeric
  - `apdd10a3b`: Jumlah realisasi:Belanja Pelaksanaan Pembangunan Desa dalam persen — numeric
  - `apdd10bb`: Jumlah realisasi:Belanja Pelaksanaan Pembangunan Desa#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09ac`: Jumlah anggaran:Belanja Pembinaan Kemasyarakatan — numeric
  - `apdd09bc`: Jumlah anggaran:Belanja Pembinaan Kemasyarakatan#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axc`: Jumlah realisasi:Belanja Pembinaan Kemasyarakatan#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1c`: Jumlah realisasi:Belanja Pembinaan Kemasyarakatan — numeric
  - `apdd10a3c`: Jumlah realisasi:Belanja Pembinaan Kemasyarakatan dalam persen — numeric
  - `apdd10bc`: Jumlah realisasi:Belanja Pembinaan Kemasyarakatan#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09ad`: Jumlah anggaran:Belanja Bidang Pemberdayaan Masyarakat — numeric
  - `apdd09bd`: Jumlah anggaran:Belanja Bidang Pemberdayaan Masyarakat#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axd`: Jumlah realisasi:Belanja Bidang Pemberdayaan Masyarakat#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1d`: Jumlah realisasi:Belanja Bidang Pemberdayaan Masyarakat — numeric
  - `apdd10a3d`: Jumlah realisasi:Belanja Bidang Pemberdayaan Masyarakat dalam persen — numeric
  - `apdd10bd`: Jumlah realisasi:Belanja Bidang Pemberdayaan Masyarakat#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09ae`: Jumlah anggaran:Belanja Bidang Pendidikan Fisik — numeric
  - `apdd09be`: Jumlah anggaran:Belanja Bidang Pendidikan Fisik#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axe`: Jumlah realisasi:Belanja Bidang Pendidikan Fisik#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1e`: Jumlah realisasi:Belanja Bidang Pendidikan Fisik — numeric
  - `apdd10a3e`: Jumlah realisasi:Belanja Bidang Pendidikan Fisik dalam persen — numeric
  - `apdd10be`: Jumlah realisasi:Belanja Bidang Pendidikan Fisik#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09af`: Jumlah anggaran:Belanja Bidang Pendidikan Non-Fisik — numeric
  - `apdd09bf`: Jumlah anggaran:Belanja Bidang Pendidikan Non-Fisik#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axf`: Jumlah realisasi:Belanja Bidang Pendidikan Non-Fisik#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1f`: Jumlah realisasi:Belanja Bidang Pendidikan Non-Fisik — numeric
  - `apdd10a3f`: Jumlah realisasi:Belanja Bidang Pendidikan Non-Fisik dalam persen — numeric
  - `apdd10bf`: Jumlah realisasi:Belanja Bidang Pendidikan Non-Fisik#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09ag`: Jumlah anggaran:Belanja Bidang Tidak Terduga — numeric
  - `apdd09bg`: Jumlah anggaran:Belanja Bidang Tidak Terduga#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axg`: Jumlah realisasi:Belanja Bidang Tidak Terduga#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1g`: Jumlah realisasi:Belanja Bidang Tidak Terduga — numeric
  - `apdd10a3g`: Jumlah realisasi:Belanja Bidang Tidak Terduga dalam persen — numeric
  - `apdd10bg`: Jumlah realisasi:Belanja Bidang Tidak Terduga#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd09ah`: Jumlah anggaran:Jumlah Belanja — numeric
  - `apdd09bh`: Jumlah anggaran:Jumlah Belanja#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd10axh`: Jumlah realisasi:Jumlah Belanja#option — categorical (1.Rupiah____, 3.Persen, 9.Missing)
  - `apdd10a1h`: Jumlah realisasi:Jumlah Belanja — numeric
  - `apdd10a3h`: Jumlah realisasi:Jumlah Belanja dalam persen — numeric
  - `apdd10bh`: Jumlah realisasi:Jumlah Belanja#sumber data — categorical (1.Dokumen, 3.Perkiraan, 9.Missing)
  - `apdd11`: Apakah pendidikan sudah masuk ke dalam RPJMDes? — categorical (1.Sudah, 3.Belum, 6.Tidak ada RPJMDES, 8.Tidak tahu)
  - `apdd12_1`: Tolong Ibu/Bapak sebutkan tiga hal utama yang menyebabkan pendidikan belum masuk ke RPJMDes#1 — string
  - `apdd12_2`: Tolong Ibu/Bapak sebutkan tiga hal utama yang menyebabkan pendidikan belum masuk ke RPJMDes#2 — string
  - `apdd12_3`: Tolong Ibu/Bapak sebutkan tiga hal utama yang menyebabkan pendidikan belum masuk ke RPJMDes#3 — string
  - `apdd13row`: jumlah baris apdd13 — numeric

#### a_pdd02.dta
- **Description**: Survey Data: Module A, Section PDD part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apdd02type`: Jenis sekolah — numeric
  - `apdd02`: Apakah di desa ini terdapat sarana [ — categorical (1.Ya, 3.Tidak ada)
  - `apdd03`: Berapa jumlah fasilitas [ — numeric
  - `apdd04x`: Jarak ke Sarana Pendidikan [ — categorical (1.Ya)
  - `apdd04`: Jarak ke Sarana Pendidikan [ — numeric
  - `apdd05x`: Waktu tempuh ke Sarana Pendidikan [ — categorical (1.Ya)
  - `apdd05dy`: Waktu tempuh ke Sarana Pendidikan [ — numeric
  - `apdd05hr`: Waktu tempuh ke Sarana Pendidikan [ — numeric
  - `apdd05mnt`: Waktu tempuh ke Sarana Pendidikan [ — numeric

#### a_pdd03.dta
- **Description**: Survey Data: Module A, Section PDD part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New wilcah — string
  - `aea`: VillageID — string
  - `apdd13type`: sequence number — string
  - `apdd13`: Sebutkan jenis kegiatan yang terkait dengan pendidikan periode 1 tahun ke belakang — string
  - `apdd14`: Masuk ke dalam kategori belanja apa kegiatan [ — categorical (1.Penyelenggaraan pemerintahan desa, 2.Pelaksanaan pembangunan desa, 3.Pembinaan masyarakat, 4.Pemberdayaan masyarakat, 95.Lainnya)
  - `apdd14oth`: Masuk ke dalam kategori belanja apa kegiatan [ — string
  - `apdd15`: Berapa jumlah realisasi dana untuk kegiatan [...] periode 1 tahun ke belakang — numeric

---

### Module B: [Module B Description]

#### b_ag01.dta
- **Description**: Survey Data: Module B, Section AG part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bag01type`: Sumber anggaran — string
  - `bag01`: Apakah dalam tahun ajaran 2015/2016, sekolah ini menerima Dana Operasional dari — categorical (1.Ya, 3.Tidak)
  - `bag02`: Berapakah jumlah dana yang diperoleh dari [ — numeric
  - `bago2doc`: sumber dokumen — categorical (1.Dokumen, 3.Perkiraan)

#### b_ag03.dta
- **Description**: Survey Data: Module B, Section AG part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bag03type`: Jenis pengeluaran — numeric
  - `bag03x`: Opsi pengeluaran — categorical (1.Ada Rp.________________, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `bag03`: Nilai pengeluaran — numeric
  - `bag03doc`: Sumber data dari nilai pengeluaran — categorical (1.Dokumen, 3.Perkiraan)
  - `bag03tyoth`: Jenis pengeluaran lainnya — string

#### b_ag04.dta
- **Description**: Survey Data: Module B, Section AG part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bag04type`: Jenis pungutan atau iuran apa saja yang dikenakan pada orang tua murid di sekola — string
  - `bag04x`: Opsi dari nilai — categorical (1.Ada Rp.____________________, 6.Tidak berlaku, 8.Tidak tahu)
  - `bag04`: Nilai pungutan — numeric
  - `bag04doc`: Sumber data dari nilai pungutan — categorical (1.Dokumen, 3.Perkiraan)
  - `bag04tyoth`: Jenis pungutan atau iuran lainnya — string

#### b_ag05.dta
- **Description**: Survey Data: Module B, Section AG part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bag05type`: sumber dana operasional dari sumber-sumber lain — string
  - `bag05x`: Opsi nilai — categorical (1.Ada Rp.____________, 6.Tidak berlaku)
  - `bag05`: Nilai dana operasional dari sumber-sumber lain — numeric
  - `bag05tyoth`: sumber dana operasional lain dari sumber-sumber lain — string

#### b_ag06.dta
- **Description**: Survey Data: Module B, Section AG part 5
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bag06a`: Persen Sumber dana operasional sekolah dari Pemerintah (Pusat, Provinsi, Kab/Kot — numeric
  - `bag06b`: Persen Sumber dana operasional sekolah dari Iuran Masyarakat Desa — numeric
  - `bag06c`: Persen Sumber dana operasional sekolah dari Pungutan/Iuran Orang Tua Murid — numeric
  - `bag06d`: Persen Sumber dana operasional sekolah dari Sumber-sumber lain — numeric
  - `bag06e`: Persen Sumber dana operasional sekolah dari Total — numeric

#### b_cov_upd.dta
- **Description**: Survey Data: Module B, Section Cover (Updated)
- **Cases**: 235
- **Variables**: 40
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bcov02a1`: Code Pewawancara — string
  - `bcov02b1`: Code Editor — string
  - `bcov02c1`: Code Supervisor — string
  - `btk`: Total Kunjungan — numeric
  - `bcov03a_1`: Tanggal Kunjungan 1 — numeric
  - `bcov03b_1`: Bulan Kunjungan 1 — numeric
  - `bcov03c_1`: Tahun Kunjungan 1 — numeric
  - `bcov04a_1`: Jam mulai kunjungan 1 — numeric
  - `bcov04b_1`: Menit mulai kunjungan 1 — numeric
  - `bcov04c_1`: Jam selesai kunjungan 1 — numeric
  - `bcov04d_1`: Menit selesai kunjungan 1 — numeric
  - `bcov05_1`: Hasil kunjungan 1 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `bcov06_1`: Alasan untuk COV05=3 kunjungan 1 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `bcov03a_2`: Tanggal Kunjungan 2 — numeric
  - `bcov03b_2`: Bulan Kunjungan 2 — numeric
  - `bcov03c_2`: Tahun Kunjungan 2 — numeric
  - `bcov04a_2`: Jam mulai kunjungan 2 — numeric
  - `bcov04b_2`: Menit mulai kunjungan 2 — numeric
  - `bcov04c_2`: Jam selesai kunjungan 2 — numeric
  - `bcov04d_2`: Menit selesai kunjungan 2 — numeric
  - `bcov05_2`: Hasil kunjungan 2 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `bcov06_2`: Alasan untuk COV05=3 kunjungan 2 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `bcov03a_3`: Tanggal Kunjungan 3 — numeric
  - `bcov03b_3`: Bulan Kunjungan 3 — numeric
  - `bcov03c_3`: Tahun Kunjungan 3 — numeric
  - `bcov04a_3`: Jam mulai kunjungan 3 — numeric
  - `bcov04b_3`: Menit mulai kunjungan 3 — numeric
  - `bcov04c_3`: Jam selesai kunjungan 3 — numeric
  - `bcov04d_3`: Menit selesai kunjungan 3 — numeric
  - `bcov05_3`: Hasil kunjungan 3 — categorical (1. Selesai)
  - `bcov06_3`: Alasan untuk COV05=3 kunjungan 3 — categorical (no labels)
  - `bcov06c`: Consent respondent — categorical (1.Ya)
  - `bcov07a`: Observasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `bcov07b`: Verifikasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `bcov08`: Pemeriksaan oleh Supervisor — categorical (1. Diperiksa Tanpa Kesalahan, 2. Diperiksa dan dikoreksi, 3. Tidak diperiksa,__)
  - `bcov08_ot`: Lainnya,___ — string
  - `bcov09`: Pemeriksaan oleh Editor — categorical (1. Data dientri, tanpa kesalahan, 2. Data dientri dan dikoreksi)
  - `bcov09_ot`: Lainnya,___ — string
  - `result_bbl`: result of principal baseline — numeric

#### b_cp.dta
- **Description**: Survey Data: Module B, Section CP part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bnote1`: Interview note — string
  - `bnote2`: Interview note — string
  - `bnote3`: Interview note — string
  - `bnote4`: Interview note — string
  - `bnote5`: Interview note — string
  - `bnote6`: Interview note — string
  - `bnote7`: Interview note — string
  - `bnote8`: Interview note — string
  - `bnote9`: Interview note — string
  - `bnote10`: Interview note — string
  - `bnote11`: Interview note — string
  - `bnote12`: Interview note — string
  - `bnote13`: Interview note — string
  - `bnote14`: Interview note — string
  - `bnote15`: Interview note — string

#### b_cp0.dta
- **Description**: Survey Data: Module B, Section CP part 2
- **Cases**: 235
- **Variables**: 15
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bcp01`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara? — categorical (1.Indonesia, 2.Melayu)
  - `bcp01oth`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara?#others — string
  - `bcp02`: Bahasa lain apa yang digunakan? — string
  - `bcp02oth`: Bahasa lain apa yang digunakan?#others — string
  - `bcp03`: Siapa saja (orang lain) selain responden yang hadir pada saat wawancara berlangs — string
  - `bcp03oth`: Siapa saja (orang lain) selain responden yang hadir pada saat wawancara berlangs — string
  - `bcp04`: Bagaimana penilaian enumerator terhadap ketepatan jawaban responden? — categorical (1.Sangat baik, 2.Baik, 3.Tidak baik)

#### b_ev01.dta
- **Description**: Survey Data: Module B, Section EV part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bev01`: Menurut Ibu/Bapak bagaimana tingkat disiplin/kehadiran murid di sekolah ini? — categorical (2.Buruk, 3.Agak baik, 4.Baik, 5.Sangat baik)
  - `bev02`: Menurut Ibu/Bapak bagaimana tingkat kemampuan belajar murid di sekolah ini? — categorical (2.Buruk, 3.Agak baik, 4.Baik, 5.Sangat baik)
  - `bev03`: Bagaimana kehadiran siswa setiap hari dipantau di sekolah ini? — string
  - `bev03oth`: Bagaimana kehadiran siswa setiap hari dipantau di sekolah ini?#others — string
  - `bev04`: Menurut Ibu/Bapak hal-hal apa yang selama ini menghambat proses belajar murid? — string
  - `bev04oth`: Menurut Ibu/Bapak hal-hal apa yang selama ini menghambat proses belajar murid?#o — string
  - `bev05`: Menurut Ibu/Bapak apa yang harus dilakukan untuk meningkatkan kualitas belajar s — string
  - `bev05oth`: Menurut Ibu/Bapak apa yang harus dilakukan untuk meningkatkan kualitas belajar s — string
  - `bev06a`: Berapa persentase murid di sekolah ini yang Lulus di jenjang sekolah dasar — numeric
  - `bev06b`: Berapa persentase murid di sekolah ini yang Melanjutkan ke jenjang sekolah menen — numeric
  - `bev06c`: Berapa persentase murid di sekolah ini yang Melanjutkan ke jenjang sekolah menen — numeric
  - `bev07`: APAKAH RESPONDEN ADALAH KEPALA SEKOLAH/WAKIL KEPALA SEKOLAH/PJS RESMI? — categorical (1.Ya, 3.Tidak)
  - `bev08`: Menurut Ibu/Bapak bagaimana tingkat kemampuan mengajar guru di sekolah ini? — categorical (2.Buruk, 3.Agak baik, 4.Baik, 5.Sangat baik)
  - `bev09`: Menurut Ibu/Bapak apakah di sekolah ini kekurangan guru? — categorical (1.Ya, 3.Tidak)
  - `bev10_1`: Mengapa Ibu/Bapak beranggapan bahwa di sekolah ini kekurangan guru? — string
  - `bev10_2`: Mengapa Ibu/Bapak beranggapan bahwa di sekolah ini kekurangan guru? — string
  - `bev10_3`: Mengapa Ibu/Bapak beranggapan bahwa di sekolah ini kekurangan guru? — string
  - `bev11_1`: Menurut Ibu/Bapak bagaimana solusi untuk mengatasi kurangnya guru di sekolah ini — string
  - `bev11_2`: Menurut Ibu/Bapak bagaimana solusi untuk mengatasi kurangnya guru di sekolah ini — string
  - `bev11_3`: Menurut Ibu/Bapak bagaimana solusi untuk mengatasi kurangnya guru di sekolah ini — string
  - `bev12x`: Pada hari sekolah biasa, berapa guru piket yang dijadwalkan dan diharapkan hadir — categorical (1.Ya, 3.Sekolah ini tidak memiliki sistem guru piket)
  - `bev12`: Pada hari sekolah biasa, berapa guru piket yang dijadwalkan dan diharapkan hadir — numeric
  - `bev13`: Apakah guru piket mendapat bimbingan atau pelatihan khusus mengenai prosedur ata — categorical (1.Ya,bentuk dan isi, 3.Tidak)
  - `bev131`: Apakah guru piket mendapat bimbingan atau pelatihan khusus mengenai prosedur ata — string
  - `bev14`: apakah guru pengganti tersebut selalu sesuai dengan mata pelajaran/kelas dari gu — categorical (1.Ya, 2.Kadang-kadang, 3.Tidak)
  - `bev15`: Pada umumnya, apa yang dilakukan oleh guru pengganti — string
  - `bev15oth`: Pada umumnya, apa yang dilakukan oleh guru pengganti #others — string
  - `bev16`: Apa yang Ibu/Bapak lakukan ketika ada seorang guru tidak hadir dikelas? — string
  - `bev16oth`: Apa yang Ibu/Bapak lakukan ketika ada seorang guru tidak hadir dikelas?#others — string
  - `bev17`: Apakah Ibu/Bapak melakukan evaluasi kinerja/prestasi guru selain SPK? — categorical (1.Ya, 3.Tidak)
  - `bev18`: Apa saja kriteria penilaian evaluasi guru tersebut? — string
  - `bev18oth`: Apa saja kriteria penilaian evaluasi guru tersebut?#others — string
  - `bev19x`: Apakah hasil evaluasi tersebut disampaikan kepada guru? — categorical (1.Ya, 3.Tidak)
  - `bev193`: Apakah hasil evaluasi tersebut disampaikan kepada guru?#alasan tidak — string
  - `bev20`: Berapa lama rentang waktu yang dibutuhkan untuk menyampaikan hasil evaluasi...? — numeric
  - `bev21`: Bagaimana hasil evaluasi tersebut disampaikan kepada guru? — categorical (1.Secara lisan, 2.Secara tertulis, 3.Secara lisan dan tertulis)
  - `bev22`: Apakah di sekolah ini pernah memberikan penghargaan (barang/sertifikat/pujian) k — categorical (1.Ya, 3.Tidak)
  - `bev23`: Apa yang dilakukan Ibu/Bapak terhadap guru yang berprestasi? — string
  - `bev23oth`: Apa yang dilakukan Ibu/Bapak terhadap guru yang berprestasi?#others — string
  - `bev28`: Bagaimana pemantauan harian yang dilakukan terhadap kehadiran guru di sekolah in — string
  - `bev28oth`: Bagaimana pemantauan harian yang dilakukan terhadap kehadiran guru di sekolah in — string
  - `bev31a`: A.     Sekolah ini sulit untuk menemukan guru pengganti untuk guru yang tidak ha — categorical (1.Sangat Setuju, 2.Setuju, 3.Tidak setuju, 4.Sangat tidak setuju)
  - `bev31b`: B.     Ketidakhadiran guru di sekolah ini menyebabkan kurangnya motivasi guru ya — categorical (1.Sangat Setuju, 2.Setuju, 3.Tidak setuju, 4.Sangat tidak setuju)
  - `bev31c`: C.     Ketidakhadiran guru di sekolah ini menyebabkan peningkatan masalah perila — categorical (1.Sangat Setuju, 2.Setuju, 3.Tidak setuju, 4.Sangat tidak setuju)
  - `bev31d`: D.     Prestasi akademik di sekolah ini menurun karena ketidakhadiran guru — categorical (1.Sangat Setuju, 2.Setuju, 3.Tidak setuju, 4.Sangat tidak setuju)
  - `bev31e`: E.     Kurangnya jumlah murid yang hadir di sekolah menyebabkan beberapa guru ti — categorical (1.Sangat Setuju, 2.Setuju, 3.Tidak setuju, 4.Sangat tidak setuju)
  - `bev31f`: F.     Kurangnya keikutsertaan dan perhatian masyarakat terhadap pendidikan untu — categorical (1.Sangat Setuju, 2.Setuju, 3.Tidak setuju, 4.Sangat tidak setuju)
  - `bev31g`: G.     Kondisi tempat tinggal yang sulit menyebabkan beberapa guru jarang hadir — categorical (1.Sangat Setuju, 2.Setuju, 3.Tidak setuju, 4.Sangat tidak setuju)

#### b_ev23.dta
- **Description**: Survey Data: Module B, Section EV part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bev24type`: Jenis perilaku buruk — string
  - `bev24`: Selama Tahun Ajaran 2015/2016 apakah Ibu/Bapak pernah mendapati guru dengan kine — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku)
  - `bev25`: Berapa jumlah guru dengan kinerja [ — numeric
  - `bev26`: Bagaimana intensitasnya? — categorical (1.Jarang, 2.Kadang-kadang, 3.Sering)
  - `bev27`: Apa yang Ibu/Bapak lakukan terhadap guru tersebut? — string
  - `bev27oth`: Apa yang Ibu/Bapak lakukan terhadap guru tersebut?#others — string
  - `bev27tyoth`: Jenis perilaku buruk lainnya — string

#### b_ev28.dta
- **Description**: Survey Data: Module B, Section EV part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bev29type`: Pihak yang diberikan laporan — string
  - `bev29`: Apakah sekolah ini melaporkan data kehadiran guru kepada [ — categorical (1.Ya, 3.Tidak)
  - `bev30`: Seberapa sering data tersebut dilaporkan kepada [ — string
  - `bev29tyoth`: Pihak lain yang diberikan laporan — string

#### b_ig01.dta
- **Description**: Survey Data: Module B, Section IG part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `big01`: Biasanya, bagaimana cara guru-guru di sekolah ini (selain Kepala Sekolah/PJS res — string
  - `big01oth`: Biasanya, bagaimana cara guru-guru di sekolah ini (selain Kepala Sekolah/PJS res — string
  - `big02`: Apakah dalam upaya mengambil gaji tersebut guru-guru — categorical (1.Ya, 3.Tidak)
  - `big03a`: Berapa jarak tempuh dari sekolah ke tempat tersebut? — numeric
  - `big03bdy`: Berapa Waktu tempuh (rata-rata) dari sekolah ke tempat tersebut?#hari — numeric
  - `big03bhr`: Berapa Waktu tempuh (rata-rata) dari sekolah ke tempat tersebut?#jam — numeric
  - `big04`: Berapa rata-rata besar ongkos yang guru-guru keluarkan untuk mencapai tempat ter — string
  - `big05`: Seberapa sering guru-guru di sekolah ini pergi ke tempat tersebut? — categorical (1.Setiap bulan, 2.      Setiap dua bula, 3.      Setiap tiga bulan)
  - `big05oth`: Seberapa sering guru-guru di sekolah ini pergi ke tempat tersebut?#others — string
  - `big06`: APAKAH RESPONDEN ADALAH KEPALA SEKOLAH/ PJS RESMI? — categorical (1.Ya, 3.Tidak)
  - `big07`: Biasanya, bagaimana cara Ibu/Bapak menerima gaji? — categorical (01.      Langsung dikirim ke rekening Bank, 02.Secara tunai dari sekolah, 03.     Secara tunai dari Kantor Dinas Pendidikan, 05.     Secara tunai dari UPPK, 95.Lainnya, 96.Belum pernah merima gaji)
  - `big07oth`: Biasanya, bagaimana cara Ibu/Bapak menerima gaji?#others — string
  - `big08`: Siapakah yang biasa mengambil gaji Ibu/Bapak dari tempat [IG07]? — string
  - `big08oth`: Siapakah yang biasa mengambil gaji Ibu/Bapak dari tempat [IG07]?#others — string
  - `big09`: Apakah untuk mengambil gaji tersebut, harus pergi ke luar desa tempat sekolah be — categorical (1.Ya, 3.Tidak)
  - `big10`: Seberapa sering [IG08] pergi ke tempat tersebut? — categorical (1.Setiap bulan, 2.      Setiap dua bula, 3.      Setiap tiga bulan, 5.      Setiap lima bulan)
  - `big10oth`: Seberapa sering [IG08] pergi ke tempat tersebut?#others — string
  - `big11a`: Berapa jarak tempuh ke tempat tersebut? — numeric
  - `big11bdy`: Berapa waktu tempuh ke tempat tersebut?#hari — numeric
  - `big11bhr`: Berapa waktu tempuh ke tempat tersebut?#jam — numeric
  - `big11bmnt`: Berapa waktu tempuh ke tempat tersebut?#menit — numeric
  - `big12`: Berapa rata-rata besar ongkos yang dikeluarkan untuk mencapai tempat tersebut se — string
  - `big14`: Apakah ada dukungan fasilitas lainnya baik berupa tunai/non tunai yang Ibu/Bapak — categorical (1.Ya, 3.Tidak)
  - `big17`: Apakah selain bekerja di sekolah ini , Ibu/Bapak juga mengajar di luar ? — categorical (1.Ya, 3.Tidak)
  - `big18`: Dimana sajakah Ibu/Bapak mengajar di luar sekolah ini? — string
  - `big19ax`: Berapa jam yang Ibu/Bapak gunakan untuk mengajar di sekolah lain tersebut?#optio — categorical (1.Ya)
  - `big19ahr`: Berapa jam yang Ibu/Bapak gunakan untuk mengajar di sekolah lain tersebut? — numeric
  - `big19bx`: Berapa jam yang Ibu/Bapak gunakan untuk mengajar di Rumah murid/ Bimbingan Belaj — categorical (6.TB)
  - `big19bhr`: Berapa jam yang Ibu/Bapak gunakan untuk mengajar di Rumah murid/ Bimbingan Belaj — numeric
  - `big19cx`: Berapa jam yang Ibu/Bapak gunakan untuk mengajar di Di rumah sendiri tersebut?#o — categorical (6.TB)
  - `big19chr`: Berapa jam yang Ibu/Bapak gunakan untuk mengajar di Di rumah sendiri tersebut? — numeric
  - `big20`: Apakah selain bekerja di sekolah ini sebagai guru, Ibu/Bapak juga menggarap laha — categorical (1.Ya, 3.Tidak)
  - `big21`: Apakah lahan pertanian/perkebunan/peternakan yang Ibu/Bapak garap tersebut adala — categorical (1.Ya, 3.Tidak)
  - `big22`: Apakah lahan/kebun/sawah/kandang tersebut berada di desa tempat sekolah ini bera — categorical (1.Ya, 3.Tidak)
  - `big23hr`: Dalam satu bulan terakhir, berapa jam kira-kira Ibu/Bapak menggarap lahan/kebun/ — numeric
  - `big24`: Apakah Ibu/Bapak memiliki pekerjaan sampingan lain selain mengajar di luar sekol — categorical (1.Ya, 3.Tidak, 6.Tidak memiliki pekerjaan sampingan)
  - `big26whr`: Total jam dalam satu bulan terakhir, berapa  jam kira-kira Ibu/Bapak melakukan p — numeric

#### b_ig13.dta
- **Description**: Survey Data: Module B, Section IG part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `big13type`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini — string
  - `big13ax`: Besaran yang diterima B-G sebelum dipotong pajak bulan lalu#option — categorical (1.Ya, 6.TB, 8.TT)
  - `big13a`: Besaran yang diterima B-G sebelum dipotong pajak bulan lalu — numeric
  - `big13bx`: Besaran yang diterima B-G sebelum dipotong pajak 12 bulan terakhir#option — categorical (1.Ya, 6.TB, 8.TT)
  - `big13b`: Besaran yang diterima B-G sebelum dipotong pajak 12 bulan terakhir — numeric

#### b_ig15.dta
- **Description**: Survey Data: Module B, Section IG part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `big15type`: Tunjangan apa saja yang diterima oleh Ibu/Bapak? — string
  - `big15ax`: Besaran yang diterima B-G sebelum dipotong pajak) bulan lalu #option — categorical (1.Ya, 6.TB, 8.TT)
  - `big15a`: Besaran yang diterima B-G sebelum dipotong pajak) bulan lalu — numeric
  - `big15bx`: Besaran yang diterima B-G sebelum dipotong pajak) bulan lalu #option — categorical (1.Ya, 6.TB, 8.TT)
  - `big15b`: Besaran yang diterima B-G sebelum dipotong pajak) 12 bulan terakhir — numeric
  - `big15tyoth`: Tunjangan lainnya — string

#### b_ig16.dta
- **Description**: Survey Data: Module B, Section IG part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `big16type`: Apakah Ibu/Bapak menerima  [ — string
  - `big16a`: A.  Tahun 2014 — categorical (1.Ya, 2.Ya,sebagian, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu)
  - `big16b`: B.  Tahun 2015 — categorical (1.Ya, 2.Ya,sebagian, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu)
  - `big16c`: C.  Tahun 2016 — categorical (1.Ya, 2.Ya,sebagian, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu)

#### b_ig25.dta
- **Description**: Survey Data: Module B, Section IG part 5
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `big25type`: Jenis pekerjaan sampingan lainnya — string
  - `big25`: Apakah Ibu/Bapak memiliki pekerjaan sampingan lain sebagai [ — categorical (1.Ya, 3.Tidak)
  - `big26hr`: Dalam satu bulan terakhir, berapa  jam kira-kira Ibu/Bapak melakukan pekerjaan s — numeric
  - `big25tyoth`: Jenis pekerjaan sampingan lainnya#others — string

#### b_ig27.dta
- **Description**: Survey Data: Module B, Section IG part 6
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `big27aa`: a.     Dari mengajar di sekolah lain bulan lalu — numeric
  - `big27ba`: a.     Dari mengajar di sekolah lain 12 bulan terakhir — numeric
  - `big27ab`: b.     Dari mengajar di rumah murid / tempat bimbingan belajar bulan lalu — numeric
  - `big27bb`: b.     Dari mengajar di rumah murid / tempat bimbingan belajar 12 bulan terakhir — numeric
  - `big27ac`: c.     Dari mengajar di rumah sendiri — numeric
  - `big27bc`: c.     Dari mengajar di rumah sendiri 12 bulan terakhir — numeric
  - `big27ad`: d.     Dari pekerjaan sampingan sektor pertanian bulan lalu — numeric
  - `big27bd`: d.     Dari pekerjaan sampingan sektor pertanian 12 bulan terakhir — numeric
  - `big27ae`: e.     Dari pekerjaan sampingan sektor non pertanian (Selain mengajar di luar se — numeric
  - `big27be`: e.     Dari pekerjaan sampingan sektor non pertanian (Selain mengajar di luar se — numeric
  - `big27af`: f.     Total dari pekerjaan sampingan bulan lalu — numeric
  - `big27bf`: f.     Total dari pekerjaan sampingan 12 bulan terakhir — numeric

#### b_ir.dta
- **Description**: Survey Data: Module B, Section IR
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bir01`: Apa jabatan Ibu/Bapak di sekolah ini — categorical (1.Kepala sekolah, 2.PJS resmi, 3.Guru)
  - `bir02`: Apakah posisi kepala sekolah saat ini sedang lowong/kosong? — categorical (3.Tidak, posisi terisi)
  - `bir03mth`: Sejak kapan posisi tersebut lowong/kosong?#Bulan — numeric
  - `bir03yr`: Sejak kapan posisi tersebut lowong/kosong?#Tahun — numeric
  - `bir04`: Apakah sekolah ini sudah memiliki PJS resmi? — categorical (no labels)
  - `bir05`: Apakah kepala sekolah/PJS resmi hari ini berhalangan hadir? — categorical (1.Ya, 3.Tidak)
  - `bir06`: Mengapa kepala sekolah/PJS resmi hari ini berhalangan hadir? — categorical (1.Melakukan kegiatan yang terkait dengan tugas mengajar, 3.Sedang sakit, 4.Urusan keluarga, 5.      Sedang menempuh pendidikan lanjutan, 98.Tidak tahu)
  - `bir06oth`: Mengapa kepala sekolah/PJS resmi hari ini berhalangan hadir?#others — string
  - `bir07x`: Sudah berapa lama kepala sekolah/PJS resmi tidak hadir di Sekolah?#option — categorical (1.Ya tahu)
  - `bir07mth`: Sudah berapa lama kepala sekolah/PJS resmi tidak hadir di Sekolah?#Bulan — numeric
  - `bir07dy`: Sudah berapa lama kepala sekolah/PJS resmi tidak hadir di Sekolah?#Hari — numeric
  - `bir09`: Jenis kelamin Kepala Sekolah/PJS? — categorical (1.Laki-laki, 3.Perempuan)
  - `bir10x`: Berapa usia Kepala Sekolah/PJS?option — categorical (1.Ya,tahu)
  - `bir10`: Berapa usia Kepala Sekolah/PJS? — numeric
  - `bir11`: Apakah Agama yang dianut Kepala Sekolah/PJS? — categorical (1.      Islam, 2.      Protestan, 3.      Katolik)
  - `bir11oth`: Apakah Agama yang dianut Kepala Sekolah/PJS?#others — string
  - `bir12`: Apa status perkawinan Kepala Sekolah/PJS? — categorical (1.Belum Menikah, 2.Menikah, 4.Cerai mati, 5.Berpisah)
  - `bir13x`: Berapa banyak anak Kepala Sekolah/PJS yang masih hidup ?#option — categorical (1.Tahu, 6.Tidak berlaku)
  - `bir13`: Berapa banyak anak Kepala Sekolah/PJS yang masih hidup ? — numeric
  - `bir14x`: Berapa banyak anak Kepala Sekolah/PJS yang tinggal bersama?#option — string
  - `bir14a`: A.     0-3 Tahun — numeric
  - `bir14b`: B.     4-6 Tahun — numeric
  - `bir14c`: C.     7-12 Tahun — numeric
  - `bir14d`: D. 13-18  Tahun — numeric
  - `bir14e`: E.> 18 Tahun — numeric
  - `bir15`: Apa status kepegawaian Kepala Sekolah/PJS? — categorical (1.Pegawai Negeri Sipil (PNS), 3.Non Pegawai Negeri Sipil (Non-PNS))
  - `bir16x`: Apa golongan PNS Kepala Sekolah/PJS?#option — categorical (1.Ya tahu)
  - `bir16`: Apa golongan PNS Kepala Sekolah/PJS? — string
  - `bir17x`: Kapan terakhir Kepala Sekolah/PJS  mendapat kenaikan golongan?#option — categorical (1.Ya tahu, 8.Tidak tahu)
  - `bir17mth`: Kapan terakhir Kepala Sekolah/PJS  mendapat kenaikan golongan?#Bulan — numeric
  - `bir17yr`: Kapan terakhir Kepala Sekolah/PJS  mendapat kenaikan golongan?#Tahun — numeric
  - `bir18`: Berapa sering Kepala Sekolah/PJS mendapatkan kenaikan golongan? — categorical (1.  Setiap tahun, 2.  Setiap 2-3 tahun, 3.  Setiap 4-5 tahun, 5.Lainnya, 8.Tidak tahu)
  - `bir18oth`: Berapa sering Kepala Sekolah/PJS mendapatkan kenaikan golongan?#others — string
  - `bir19`: Apa pendidikan tertinggi yang ditamatkan Kepala Sekolah/PJS? — categorical (1.SMA/MA/sederaja, 2.D1/D2/D3, 3.D4/S1, 4.S2)
  - `bir20`: Apakah Kepala Sekolah/PJS  berasal dari jurusan kependidikan? — categorical (1.Ya, 3.Tidak)
  - `bir21`: Seberapa baik Kepala Sekolah/PJS menguasai bahasa yang dipakai oleh ... — categorical (1.Tidak lancar/fasih, 2.Kurang lancar, 3.Cukup lancar, 4.Lancar, 5.Sangat lancar)
  - `bir22`: Di mana tempat kelahiran  Kepala Sekolah/PJS? — categorical (1.Di desa/kampung/kelurahan yang sama dengan lokasi sekolah, 2.Di desa/kampung/kelurahan yang berbeda dengan lokasi sekolah, namun masih dalam satu kecamatan, 3.Di kecamatan yang berbeda dengan lokasi sekolah, namun masih dalam satu kabupaten, 4.Di kabupaten yang berbeda dengan lokasi sekolah, namun masih dalam satu provinsi, 5.Provinsi lain,)
  - `bir225`: Di mana tempat kelahiran  Kepala Sekolah/PJS?#Propinsi lainnya — string
  - `bir226`: Di mana tempat kelahiran  Kepala Sekolah/PJS?#Negara lain — string
  - `bir27`: PILIH TEMPAT TINGGAL YANG FREKUENSINYA PALING SERING — categorical (1.  TEMPAT TINGGAL 1, 2.  TEMPAT TINGGAL 2)
  - `bir28`: Dalam 10 hari terakhir , dimanakah Kepala Sekolah/PJS bertempat tinggal? — categorical (1.  TEMPAT TINGGAL 1, 2.  TEMPAT TINGGAL 2, 3.  TEMPAT TINGGAL 3)
  - `bir29x`: Sejak kapan Kepala Sekolah/PJS  mulai tinggal di [IR27]?#option — categorical (1.Ya, 8.Tidak tahu)
  - `bir29`: Sejak kapan Kepala Sekolah/PJS  mulai tinggal di [IR27]? — numeric
  - `bir30x`: Kira-kira, berapa jarak dari [IR27] ke sekolah ini?#option — categorical (1.Ya, 8.Tidak tahu)
  - `bir30`: Kira-kira, berapa jarak dari [IR27] ke sekolah ini? — numeric
  - `bir31`: Apa alat transportasi yang biasa digunakan oleh Kepala Sekolah/PJS dari[IR27]men — string
  - `bir31oth`: Apa alat transportasi yang biasa digunakan oleh Kepala Sekolah/PJS dari [IR27] m — string
  - `bir32x`: Rata-rata, berapa lama perjalanan dari [IR27]  ke sekolah ini #option — categorical (1.Ya)
  - `bir32hr`: Rata-rata, berapa lama perjalanan dari [IR27]  ke sekolah ini #dlm jam — numeric
  - `bir32mnt`: Rata-rata, berapa lama perjalanan dari [IR27]  ke sekolah ini #dlm menit — numeric
  - `bir33x`: Rata-rata, berapa biaya transportasi yang dikeluarkan sekali #option — categorical (1.Ya, 8.Tidak tahu)
  - `bir33`: Rata-rata, berapa biaya transportasi yang dikeluarkan sekali — string
  - `bir34`: Apakah saat ini Kepala Sekolah/PJS  terlibat aktif atau bekerja di organisasi — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)

#### b_ir23.dta
- **Description**: Survey Data: Module B, Section IR part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bir23type`: Tempat tinggal ke... — string
  - `bir23`: Dimana biasanya Kepala Sekolah/PJS tinggal dalam setahun terakhir? — categorical (1.Di desa/kampung/kelurahan yang sama dengan lokasi sekolah, 2.Di desa/kampung/kelurahan yang berbeda dengan lokasi sekolah, namun masih dalam satu kecamatan, 3.Di kecamatan yang berbeda dengan lokasi sekolah, namun masih dalam satu kabupaten, 4.Di kabupaten yang berbeda dengan lokasi sekolah, namun masih dalam satu provinsi, 5.Provinsi lain,, 6.Di Negara lain)
  - `bir235`: Dimana biasanya Kepala Sekolah/PJS tinggal dalam setahun terakhir?#propinsi lain — string
  - `bir236`: Dimana biasanya Kepala Sekolah/PJS tinggal dalam setahun terakhir?#Negeri lain — string
  - `bir24`: Apa alasan Kepala Sekolah/PJS bertempat tinggal  di [IR23]? — string
  - `bir24oth`: Apa alasan Kepala Sekolah/PJS bertempat tinggal  di [IR23]?#others — string
  - `bir25`: Dalam setahun terakhir, berapa sering Kepala Sekolah/PJS tinggal di [IR23]? — numeric
  - `bir25x`: Dalam setahun terakhir, berapa sering Kepala Sekolah/PJS tinggal di [IR23]?#satu — categorical (1.Hari, 2.Minggu, 3.Dua minggu, 4.Bulan, 5.3 Bulan, 6.6 Bulan, 7. Tahun)
  - `bir26`: Dalam setahun terakhir, apakah selain [IR23], Kepala Sekolah/PJS tinggal/berkunj — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `bir25num`: Dummy — numeric

#### b_ir35.dta
- **Description**: Survey Data: Module B, Section IR part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bir35type`: Jenis Ormas — string
  - `bir35`: Apakah Kepala sekolah/PJS aktif di [...]?: — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `bir36`: Apakah [...] berada di desa tempat sekolah berada? — categorical (1.Ya, 3.Tidak)
  - `bir35tyoth`: Jenis ormas lainnya — string

#### b_is01.dta
- **Description**: Survey Data: Module B, Section IS part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bis01type`: Jenis Kurikulum — string
  - `bis01`: Apakah di tahun ajaran 2015/2016, sekolah ini menggunakan [...] ? — categorical (1.Ya, 3.Tidak)
  - `bis02a`: Kelas mana saja yang menggunakan [...] tersebut? — numeric
  - `bis02b`: Kelas mana saja yang menggunakan [...] tersebut? — numeric
  - `bis02c`: Kelas mana saja yang menggunakan [...] tersebut? — numeric
  - `bis02d`: Kelas mana saja yang menggunakan [...] tersebut? — numeric
  - `bis02e`: Kelas mana saja yang menggunakan [...] tersebut? — numeric
  - `bis02f`: Kelas mana saja yang menggunakan [...] tersebut? — numeric

#### b_is03.dta
- **Description**: Survey Data: Module B, Section IS part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bis03a`: Pada TA 2015/2016,apakah mempunyai Rencana Kerja Jarak Menengah (RKJM)? — categorical (1.Ya, 3.Tidak)
  - `bis03b`: Pada TA 2015/2016,apakah mempunyai Rencana Kerja Tahunan (RKT)? — categorical (1.Ya, 3.Tidak)
  - `bis03c`: Pada TA 2015/2016,apakah mempunyai Dokumen Perencanaan Anggaran (DPA)? — categorical (1.Ya, 3.Tidak)
  - `bis03d`: Pada TA 2015/2016,apakah mempunyai Rencana Pelaksanaan Pembelajaran (RPP)? — categorical (1.Ya,semua guru, 2.Ya,sebagian, 3.Tidak ada)
  - `bis04mth`: Kapan tahun ajaran 2015/2016 dimulai?#Bulan — numeric
  - `bis04yr`: Kapan tahun ajaran 2015/2016 dimulai?#Tahun — numeric
  - `bis05oth`: Dalam tahun ajaran 2015/2016,  berapa  lama sekolah mendapat lainnya — string
  - `bis05ax`: Berapa  lama sekolah mendapat Hari libur keagamaan Idul Fitri — categorical (1.Ya, 8.Tidak)
  - `bis05a`: Berapa  lama sekolah mendapat Hari libur keagamaan Idul Fitri — numeric
  - `bis05bx`: Berapa  lama sekolah mendapat Hari libur keagamaan Natal — categorical (1.Ya, 8.Tidak)
  - `bis05b`: Berapa  lama sekolah mendapat Hari libur keagamaan Natal — numeric
  - `bis05cx`: Berapa  lama sekolah mendapat Hari libur akademik (libur semester / kenaikan kel — categorical (1.Ya, 8.Tidak)
  - `bis05c`: Berapa  lama sekolah mendapat Hari libur akademik (libur semester / kenaikan kel — numeric
  - `bis05vx`: Berapa  lama sekolah mendapat Lainnya — categorical (1.Ya, 8.Tidak, 9.Missing)
  - `bis05v`: Berapa  lama sekolah mendapat Lainnya — numeric
  - `bis06`: berapa jumlah hari efektif murid di sekolah pada tahun ajaran 2015/2016 (Juli 20 — numeric
  - `bis08a`: Berapa jarak tempuh dari rumah siswa terjauh ke sekolah ?#km — numeric
  - `bis08bhr`: Berapa waktu tempuh dari rumah siswa terjauh ke sekolah ?#jam — numeric
  - `bis08bmnt`: Berapa waktu tempuh dari rumah siswa terjauh ke sekolah ?#menit — numeric
  - `bis09`: Bahasa utama apa yang digunakan pada keseluruhan/sebagian besar kegiatan belajar — categorical (1.Indonesia, 2.Melayu, 5.Dayak, 6.Manggarai)
  - `bis09oth`: Bahasa utama apa yang digunakan pada keseluruhan/sebagian besar kegiatan belajar — string
  - `bis10`: Bahasa lain apa yang digunakan pada kegiatan belajar mengajar di sekolah ini? — string
  - `bis10oth`: Bahasa lain apa yang digunakan pada kegiatan belajar mengajar di sekolah ini?#ot — string
  - `bis11`: Apakah sekolah ini menggunakan buku paket tertentu ? — categorical (1.Ya, 3.Tidak)
  - `bis12`: Buku pegangan/paket mata pelajaran apa saja yang disediakan di sekolah ini? — string
  - `bis12oth`: Buku pegangan/paket mata pelajaran apa saja yang disediakan di sekolah ini?#othe — string
  - `bis13`: Apakah di sekolah ini ada satu ruang kelas yang digunakan oleh lebih dari satu r — categorical (1.Ya, 3.Tidak)
  - `bis14`: Apakah selain guru agama dan olah raga, di sekolah ini ada guru kelas yang menga — categorical (1.Ya, 3.Tidak)
  - `bis15a`: Pada umumnya, satu jam pelajaran di sekolah ini sama dengan berapa menit?#kelas — numeric
  - `bis15b`: Pada umumnya, satu jam pelajaran di sekolah ini sama dengan berapa menit?#kelas — numeric
  - `bis15c`: Pada umumnya, satu jam pelajaran di sekolah ini sama dengan berapa menit?#kelas — numeric
  - `bis15d`: Pada umumnya, satu jam pelajaran di sekolah ini sama dengan berapa menit?#kelas — numeric
  - `bis15e`: Pada umumnya, satu jam pelajaran di sekolah ini sama dengan berapa menit?#kelas — numeric
  - `bis15f`: Pada umumnya, satu jam pelajaran di sekolah ini sama dengan berapa menit?#kelas — numeric
  - `bis16a`: Pada umumnya, berapa jam pelajaran guru mengajar di dalam kelas selama satu ming — numeric
  - `bis16b`: Pada umumnya, berapa jam pelajaran guru mengajar di dalam kelas selama satu ming — numeric
  - `bis16c`: Pada umumnya, berapa jam pelajaran guru mengajar di dalam kelas selama satu ming — numeric
  - `bis16d`: Pada umumnya, berapa jam pelajaran guru mengajar di dalam kelas selama satu ming — numeric
  - `bis16e`: Pada umumnya, berapa jam pelajaran guru mengajar di dalam kelas selama satu ming — numeric
  - `bis16f`: Pada umumnya, berapa jam pelajaran guru mengajar di dalam kelas selama satu ming — numeric
  - `bis17`: Selama tahun ajaran 2015/2016, apakah kegiatan belajar mengajar di sekolah ini p — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `bis18brs`: Variable tambahan jumlah baris IS18 — numeric
  - `bis28`: Pernahkah pengawas sekolah atau pejabat dari Dinas Pendidikan/Kantor Kemenag/UPT — categorical (1.Ya,pernah, 3.Belum pernah)
  - `bis29x`: Kapan terakhir kali pengawas sekolah atau pejabat dari Dinas Pendidikan/Kantor K — categorical (1.Ya,pernah, 8.Tidak tahu)
  - `bis29mth`: Kapan terakhir kali pengawas sekolah atau pejabat dari Dinas Pendidikan/Kantor K — numeric
  - `bis29yr`: Kapan terakhir kali pengawas sekolah atau pejabat dari Dinas Pendidikan/Kantor K — numeric
  - `bis30`: Dinas Pendidikan/Kantor Kemenag/UPTD/Yayasan melakukan supervisi belajar mengaja — numeric
  - `bis31x`: Apakah sekolah ini memiliki tenaga tata usaha yang tidak dirangkap oleh guru?#op — categorical (1.Ya,pernah, 3.Tidak)
  - `bis311`: Apakah sekolah ini memiliki tenaga tata usaha yang tidak dirangkap oleh guru? — numeric
  - `bis32`: Apakah di sekolah ini ada Program Pemberian Makanan Tambahan untuk Anak Sekolah — categorical (1.Ya,pernah, 3.Tidak)
  - `bis33`: Berapa kali dalam sebulan sekolah ini meyediakan makanan tambahan dalam rangka P — numeric

#### b_is07.dta
- **Description**: Survey Data: Module B, Section IS part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bis07type`: Waktu Kegiatan Belajar Mengajar — numeric
  - `bis07ax`: Jenis kelas pagi atau siang pada senin-Kamis — string
  - `bis07ahrsa`: Senin-Kamis#jam mulai Pagi — numeric
  - `bis07amtsa`: Senin-Kamis#menit mulai Pagi — numeric
  - `bis07ahrea`: Senin-Kamis#jam akhir Pagi — numeric
  - `bis07amtea`: Senin-Kamis#menit akhir Pagi — numeric
  - `bis07ahrsb`: Senin-Kamis#jam mulai Siang — numeric
  - `bis07amtsb`: Senin-Kamis#menit mulai Siang — numeric
  - `bis07ahreb`: Senin-Kamis#jam akhir Siang — numeric
  - `bis07amteb`: Senin-Kamis#menit akhir Siang — numeric
  - `bis07bx`: Jenis kelas pagi atau siang pada Jumat — string
  - `bis07bhrsa`: Jumat#jam mulai Pagi — numeric
  - `bis07bmtsa`: Jumat#menit mulai Pagi — numeric
  - `bis07bhrea`: Jumat#jam akhir Pagi — numeric
  - `bis07bmtea`: Jumat#menit akhir Pagi — numeric
  - `bis07bhrsb`: Jumat#jam mulai Siang — numeric
  - `bis07bmtsb`: Jumat#menit mulai Siang — numeric
  - `bis07bhreb`: Jumat#jam akhir Siang — numeric
  - `bis07bmteb`: Jumat#menit akhir Siang — numeric
  - `bis07cx`: Jenis kelas pagi atau siang pada Jumat — string
  - `bis07chrsa`: Sabtu#jam mulai Pagi — numeric
  - `bis07cmtsa`: Sabtu#menit mulai Pagi — numeric
  - `bis07chrea`: Sabtu#jam akhir Pagi — numeric
  - `bis07cmtea`: Sabtu#menit akhir Pagi — numeric
  - `bis07chrsb`: Sabtu#jam mulai Siang — numeric
  - `bis07cmtsb`: Sabtu#menit mulai Siang — numeric
  - `bis07chreb`: Sabtu#jam akhir Siang — numeric
  - `bis07cmteb`: Sabtu#menit akhir Siang — numeric

#### b_is18.dta
- **Description**: Survey Data: Module B, Section IS part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bis18type`: Nomor urut waktu kejadian — string
  - `bis18smth`: Kapan hal itu terjadi?#Bulan mulai — numeric
  - `bis18syr`: Kapan hal itu terjadi?#Tahun mulai — numeric
  - `bis18emth`: Kapan hal itu terjadi?#Sampai bulan — numeric
  - `bis18eyr`: Kapan hal itu terjadi?#Sampai tahun — numeric
  - `bis19`: Berapa lama kegiatan belajar mengajar terhenti?#hari — string
  - `bis20`: Apa penyebab terhentinya kegiatan belajar tersebut — string
  - `bis20oth`: Apa penyebab terhentinya kegiatan belajar tersebut#others — string
  - `bis21`: Apa yang Ibu/Bapak lakukan untuk menggantikan jam pelajaran ? — string
  - `bis21oth`: Apa yang Ibu/Bapak lakukan untuk menggantikan jam pelajaran ?#others — string

#### b_is22.dta
- **Description**: Survey Data: Module B, Section IS part 5
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bis22type`: BIS22TYPE — string
  - `bis22x`: Menurut Ibu/Bapak berapa jarak dari sekolah ke...#option — categorical (1.Tahu, 8.Tidak tahu)
  - `bis22`: Menurut Ibu/Bapak berapa jarak dari sekolah ke... — numeric
  - `bis23dy`: Menurut Ibu/Bapak berapa rata-rata waktu tempuh dari Sekolah ke [.....]?#hari — numeric
  - `bis23hr`: Menurut Ibu/Bapak berapa rata-rata waktu tempuh dari Sekolah ke [.....]?#jam — numeric
  - `bis23mnt`: Menurut Ibu/Bapak berapa rata-rata waktu tempuh dari Sekolah ke [.....]?#menit — numeric

#### b_is24.dta
- **Description**: Survey Data: Module B, Section IS part 6
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bis24type`: Jenis Rapat — string
  - `bis24`: Dalam tahun ajaran 2015/2016 apakah sekolah ini pernah melakukan/ mengikuti [... — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `bis25`: Apakah [...] dilakukan secara rutin? — categorical (1.Ya,rutin, 3.Tidak,insidental, 8.Tidak tahu)
  - `bis26`: Selama Tahun Ajaran 2015/2016 berapa kali [...] telah dilaksanakan? — numeric
  - `bis27`: Topik apa saja yang dibahas dalam [...]? — string
  - `bis27oth`: Topik apa saja yang dibahas dalam [...]? #others — string
  - `bis24tyoth`: Jenis rapat lainnya — string

#### b_kk01.dta
- **Description**: Survey Data: Module B, Section KK part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bkk01`: Apakah Sekolah ini sudah memiliki Komite Sekolah? — categorical (1.Ya, 3.Tidak)
  - `bkk02x`: Berapakah jumlah anggota Komite Sekolah di sekolah ini?#option — categorical (1.Ya,ada, 8.Tidak tahu)
  - `bkk02`: Berapakah jumlah anggota Komite Sekolah di sekolah ini? — numeric
  - `bkk03`: Bagaimanakah anggota Komite Sekolah di sekolah ini dipilih? — categorical (1. Seluruh anggota dipilih oleh orang tua murid, 2. Sebagian anggota dipilih oleh orang tua murid, 3. Anggota tidak dipilih oleh orang tua murid, 5. Lainnya)
  - `bkk03oth`: Bagaimanakah anggota Komite Sekolah di sekolah ini dipilih?#others — string
  - `bkk04x`: Kapan terakhir kali diadakan rapat yang melibatkan Komite Sekolah di sekolah ini — categorical (1.Ya,ada, 8.Tidak tahu)
  - `bkk04mth`: Kapan terakhir kali diadakan rapat yang melibatkan Komite Sekolah di sekolah ini — numeric
  - `bkk04yr`: Kapan terakhir kali diadakan rapat yang melibatkan Komite Sekolah di sekolah ini — numeric
  - `bkk05x`: Dalam tahun ajaran 2015/2016, berapa kali sekolah melakukan rapat dengan Komite — categorical (1.Ya,ada, 8.Tidak tahu)
  - `bkk05`: Dalam tahun ajaran 2015/2016, berapa kali sekolah melakukan rapat dengan Komite — numeric
  - `bkk06`: Manakah di antara kegiatan berikut ini yang pernah melibatkan Komite Sekolah di — string
  - `bkk06oth`: Manakah di antara kegiatan berikut ini yang pernah melibatkan Komite Sekolah di — string
  - `bkk07`: Bagaimana kerja sama antara sekolah dan komite sekolah untuk kepentingan kualita — numeric

#### b_lk.dta
- **Description**: Survey Data: Module B, Section LK
- **Cases**: 235
- **Variables**: 8
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `blk01cd`: Kode Propinsi — numeric
  - `blk02cd`: Kode Kabupaten/Kota — numeric
  - `blk03cd`: Code Kecamatan — numeric
  - `blk04cd`: Kode Kel/Desa — numeric
  - `blk08x`: Telepon — categorical (6. Tidak ada)
  - `blk09x`: hp — categorical (1. Handphone, 6. Tidak ada)

#### b_ot01.dta
- **Description**: Survey Data: Module B, Section OT part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bot01`: Bertanya/menyampaikan pendapat/keluhan terkait dengan proses belajar mengajar, f — categorical (1.Ya, 3.Tidak)
  - `bot02`: Bertanya/menyampaikan pendapat/keluhan terkait dengan proses belajar mengajar, f — string
  - `b0t02oth`: Bertanya/menyampaikan pendapat/keluhan terkait dengan proses belajar mengajar, f — string
  - `bot03`: Bagaimana respon pihak sekolah terhadap pertanyaan/keluhan yang disampaikan oleh — string
  - `b0t03oth`: Bagaimana respon pihak sekolah terhadap pertanyaan/keluhan yang disampaikan oleh — string
  - `bot04a`: a.     Keinginan orang tua/wali murid untuk menyekolahkan anaknya — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik)
  - `bot04b`: b.     Keinginan orang tua/wali murid membantu anak belajar di rumah? — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik)
  - `bot04c`: c.     Kemampuan orang tua/wali murid di sekolah ini dalam membantu anak belajar — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik, 8.Tidak tahu)
  - `bot04d`: d.     Perhatian orang tua pada proses belajar mengajar di sekolah ? — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik)
  - `bot04e`: e.     Keterlibatan orang tua dalam kegiatan-kegiatan yang diselenggarakan sekol — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik)
  - `bot04f`: f.     Kepedulian orang tua pada hasil pendidikan anak seperti nilai rapor — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik)
  - `bot04g`: g.     Kepedulian orang tua pada kebutuhan sekolah akan dana/tenaga/ sumberdaya — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik, 8.Tidak tahu)
  - `bot04h`: h.     Komunikasi antara orang tua dan Komite Sekolah (KS) — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik, 6.KS/KPL belum ada, 8.Tidak tahu)

#### b_ot05.dta
- **Description**: Survey Data: Module B, Section OT part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bot05type`: Informasi tentang Sekolah — string
  - `bot05`: Selama tahun ajaran 2015/2016, apakah informasi tentang [ — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku)
  - `bot06`: Media apa yang digunakan untuk penyebarluasan informasi [ — string
  - `bot06oth`: Media apa yang digunakan untuk penyebarluasan informasi [ — string

#### b_pg.dta
- **Description**: Survey Data: Module B, Section PG
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bpg01x`: Sejak kapan [NAMA KEPALA SEKOLAH/PJS] menjabat sebagai kepala sekolah/PJS di sek — categorical (1.Ya, 8.Tidak tahu)
  - `bpg01mth`: Sejak kapan [NAMA KEPALA SEKOLAH/PJS] menjabat sebagai kepala sekolah/PJS di sek — numeric
  - `bpg01yr`: Sejak kapan [NAMA KEPALA SEKOLAH/PJS] menjabat sebagai kepala sekolah/PJS di sek — numeric
  - `bpg02`: [NAMA KEPALA SEKOLAH/PJS] pernah juga menjabat sebagai kepala sekolah/PJS di sek — categorical (1.Ya, 3.Tidak)
  - `bpg03x`: Kapan pertama kali menjabat sebagai kepala sekolah/PJS?#option — categorical (1.Ya, 8.Tidak tahu)
  - `bpg03mth`: Kapan pertama kali menjabat sebagai kepala sekolah/PJS?#Bulan — numeric
  - `bpg03yr`: Kapan pertama kali menjabat sebagai kepala sekolah/PJS?#Tahun — numeric
  - `bpg04`: Apakah selain sebagai kepala sekolah, juga mengajar di kelas? — categorical (1.Ya, 3.Tidak)
  - `bpg05x`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#opt — string
  - `bpg05a`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `bpg05b`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `bpg05c`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `bpg05d`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `bpg05e`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `bpg05f`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `bpg06x`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#option — string
  - `bpg06a`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 1 — numeric
  - `bpg06b`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 2 — numeric
  - `bpg06c`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 3 — numeric
  - `bpg06d`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 4 — numeric
  - `bpg06e`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 5 — numeric
  - `bpg06f`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 6 — numeric
  - `bpg07`: Apakah Anda pernah mengikuti pelatihan di bidang pendidikan? — categorical (1.Pernah, 3.Tidak, 8.Tidak tahu)
  - `bpg10a`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ek — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10b`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #An — categorical (2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10c`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Kr — categorical (2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10d`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Su — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10e`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Da — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10f`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Di — categorical (2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10g`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ce — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10h`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Mu — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10i`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Te — categorical (2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10j`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ko — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10k`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Pe — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10l`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Te — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10m`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Si — categorical (2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10n`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ha — categorical (2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10o`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ti — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10p`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ce — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10q`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Te — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai, 9.Missing)
  - `bpg10r`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #St — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10s`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ko — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)
  - `bpg10t`: Silahkan ungkapkan karakteristik mana saja yang sesuai dengan diri Ibu/Bapak #Ti — categorical (1. Sangat Tidak Sesuai, 2. Tidak Sesuai, 3. Sesuai, 4.Sangat sesuai)

#### b_pg08.dta
- **Description**: Survey Data: Module B, Section PG part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `bea`: Village ID — string
  - `bscid`: SCHOOL ID — string
  - `bid`: TEACHER ID — string
  - `bpg08type`: Jenis pelatihan — string
  - `bpg08`: pakah Ibu/Bapak pernah mengikuti pelatihan khusus dengan topik [ — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `bpg09x`: Dalam 3 tahun terakhir, berapa kali Ibu/Bapak mengikuti pelatihan [ — categorical (1.Tahu)
  - `bpg09`: Dalam 3 tahun terakhir, berapa kali Ibu/Bapak mengikuti pelatihan [ — numeric
  - `bpg08tyoth`: Jenis pelatihan lainnya — string



### Module C: [Module C Description]

#### c_cov_upd.dta
- **Description**: Survey Data: Module C, Section Cover (Updated)
- **Cases**: 235
- **Variables**: 40
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ccov02a1`: Code Pewawancara — string
  - `ccov02b1`: Code Editor — string
  - `ccov02c1`: Code Supervisor — string
  - `ctk`: Total Kunjungan — numeric
  - `ccov03a_1`: Tanggal Kunjungan 1 — numeric
  - `ccov03b_1`: Bulan Kunjungan 1 — numeric
  - `ccov03c_1`: Tahun Kunjungan 1 — numeric
  - `ccov04a_1`: Jam mulai kunjungan 1 — numeric
  - `ccov04b_1`: Menit mulai kunjungan 1 — numeric
  - `ccov04c_1`: Jam selesai kunjungan 1 — numeric
  - `ccov04d_1`: Menit selesai kunjungan 1 — numeric
  - `ccov05_1`: Hasil kunjungan 1 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ccov06_1`: Alasan untuk COV05=3 kunjungan 1 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `ccov03a_2`: Tanggal Kunjungan 2 — numeric
  - `ccov03b_2`: Bulan Kunjungan 2 — numeric
  - `ccov03c_2`: Tahun Kunjungan 2 — numeric
  - `ccov04a_2`: Jam mulai kunjungan 2 — numeric
  - `ccov04b_2`: Menit mulai kunjungan 2 — numeric
  - `ccov04c_2`: Jam selesai kunjungan 2 — numeric
  - `ccov04d_2`: Menit selesai kunjungan 2 — numeric
  - `ccov05_2`: Hasil kunjungan 2 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ccov06_2`: Alasan untuk COV05=3 kunjungan 2 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `ccov03a_3`: Tanggal Kunjungan 3 — numeric
  - `ccov03b_3`: Bulan Kunjungan 3 — numeric
  - `ccov03c_3`: Tahun Kunjungan 3 — numeric
  - `ccov04a_3`: Jam mulai kunjungan 3 — numeric
  - `ccov04b_3`: Menit mulai kunjungan 3 — numeric
  - `ccov04c_3`: Jam selesai kunjungan 3 — numeric
  - `ccov04d_3`: Menit selesai kunjungan 3 — numeric
  - `ccov05_3`: Hasil kunjungan 3 — categorical (1. Selesai)
  - `ccov06_3`: Alasan untuk COV05=3 kunjungan 3 — categorical (no labels)
  - `ccov06c`: Consent respondent — categorical (1.Ya, 3.Tidak)
  - `ccov07a`: Observasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `ccov07b`: Verifikasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `ccov08`: Pemeriksaan oleh Supervisor — categorical (1. Diperiksa tanpa kesalahan, 2. Diperiksa dan dikoreksi, 3. Tidak diperiksa,__)
  - `ccov08_ot`: Lainnya,___ — string
  - `ccov09`: Pemeriksaan oleh Editor — categorical (1. Data dientri, tanpa kesalahan, 2. Data dientri dan dikoreksi)
  - `ccov09_ot`: Lainnya,___ — string
  - `result_cbl`: result of teacher baseline — categorical (Interviewed)

#### c_cp.dta
- **Description**: Survey Data: Module C, Section CP part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cnote1`: Interview note — string
  - `cnote2`: Interview note — string
  - `cnote3`: Interview note — string
  - `cnote4`: Interview note — string
  - `cnote5`: Interview note — string
  - `cnote6`: Interview note — string
  - `cnote7`: Interview note — string
  - `cnote8`: Interview note — string
  - `cnote9`: Interview note — string
  - `cnote10`: Interview note — string
  - `cnote11`: Interview note — string
  - `cnote12`: Interview note — string
  - `cnote13`: Interview note — string
  - `cnote14`: Interview note — string
  - `cnote15`: Interview note — string

#### c_cp0.dta
- **Description**: Survey Data: Module C, Section CP part 2
- **Cases**: 235
- **Variables**: 15
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ccp01`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara? — categorical (1.Indonesia, 2.Melayu)
  - `ccp01oth`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara?#others — string
  - `ccp02`: Bahasa lain apa yang digunakan? — string
  - `ccp02oth`: Bahasa lain apa yang digunakan?#others — string
  - `ccp03`: Siapa saja (orang lain) selain responden yang hadir pada saat wawancara berlangs — string
  - `ccp03oth`: Siapa saja (orang lain) selain responden yang hadir pada saat wawancara berlangs — string
  - `ccp04`: Bagaimana penilaian enumerator terhadap ketepatan jawaban responden? — categorical (1.Sangat baik, 2.Baik, 3.Tidak baik, 4.Sangat tidak baik)

#### c_ig01.dta
- **Description**: Survey Data: Module C, Section IG part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig01`: APA STATUS GURU? — categorical (1.PNS, 3.NON PNS/CPNS)
  - `cig03`: Apakah ada dukungan fasilitas lainnya baik berupa tunai/non tunai yang Ibu/Bapak — categorical (1.Ada, 3.Tidak ada, 9.Missing)
  - `cig05`: APA STATUS GURU? — categorical (1.PNS, 3.NON PNS/CPNS)
  - `cig07`: Apakah ada dukungan fasilitas lainnya baik berupa tunai/non tunai yang Ibu/Bapak — categorical (1.Ada, 3.Tidak ada)
  - `cig16`: Apakah selain bekerja di sekolah ini sebagai guru, Ibu/Bapak memiliki pekerjaan — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `cig17`: Dimana sajakah Ibu/Bapak mengajar di luar sekolah ini? — string
  - `cig17oth`: Dimana sajakah Ibu/Bapak mengajar di luar sekolah ini?#others — string
  - `cig18x`: Berapa hari/jam yang Ibu/Bapak gunakan untuk mengajar di luar sekolah tersebut?# — string
  - `cig18ahr`: Berapa hari/jam yang Ibu/Bapak gunakan untuk mengajar di luar sekolah tersebut?# — numeric
  - `cig18bhr`: Berapa hari/jam yang Ibu/Bapak gunakan untuk mengajar di luar sekolah tersebut?# — numeric
  - `cig18chr`: Berapa hari/jam yang Ibu/Bapak gunakan untuk mengajar di luar sekolah tersebut?# — numeric
  - `cig19`: Ibu/Bapak juga menggarap lahan pertanian/perkebunan/peternakan? — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `cig20`: Apakah lahan pertanian/perkebunan/peternakan yang Ibu/Bapak garap tersebut adala — categorical (1.Ya, 3.Tidak)
  - `cig21`: Apakah lahan/kebun/sawah/kandang tersebut berada di desa tempat sekolah ini bera — categorical (1.Ya, 3.Tidak)
  - `cig22hr`: Dalam satu bulan terakhir, berapa jam kira-kira Ibu/Bapak menggarap lahan/kebun/ — numeric
  - `cig23`: Apakah Ibu/Bapak memiliki pekerjaan sampingan lain selain mengajar di luar sekol — categorical (1.Ya, 3.Tidak, 6.Tidak memiliki pekerjaan sampingan, 9.Missing)
  - `cig25hrw`: Total jam kira-kira Ibu/Bapak melakukan pekerjaan sampingan ? — numeric
  - `cig26aa`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari mengajar di sekolah lain?# — numeric
  - `cig26ba`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari mengajar di sekolah lain?# — numeric
  - `cig26ab`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari mengajar di rumah murid / — numeric
  - `cig26bb`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari mengajar di rumah murid / — numeric
  - `cig26ac`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari mengajar di tempat lainnya — numeric
  - `cig26bc`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari mengajar di tempat lainnya — numeric
  - `cig26ad`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari pekerjaan sampingan sektor — numeric
  - `cig26bd`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari pekerjaan sampingan sektor — numeric
  - `cig26ae`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari pekerjaan sampingan sektor — numeric
  - `cig26be`: Berapa kira-kira rata-rata penghasilan Ibu/Bapak Dari pekerjaan sampingan sektor — numeric
  - `cig26af`: Total dari pekerjaan sampingan Bulan lalu — numeric
  - `cig26bf`: Total dari pekerjaan sampingan 12 bulan terakhir — numeric

#### c_ig02.dta
- **Description**: Survey Data: Module C, Section IG part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig02type`: Jenis pendapatan — string
  - `cig02ax`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini#Bulan lalu#option — categorical (1.Rp.____, 6.TB, 8.Tidak tahu, 9.Missing)
  - `cig02a`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini#Bulan lalu — numeric
  - `cig02bx`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini#12 Bulan terakhir#opti — categorical (1.Rp.____, 6.TB, 8.Tidak tahu, 9.Missing)
  - `cig02b`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini#12 Bulan terakhir — numeric

#### c_ig04.dta
- **Description**: Survey Data: Module C, Section IG part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig04type`: Jenis tunjangan — string
  - `cig04ax`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#Bulan lalu#option — categorical (1.Rp.____, 6.TB, 8.Tidak tahu, 9.Missing)
  - `cig04a`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#Bulan lalu — numeric
  - `cig04bx`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#12 Bulan terakhir#option — categorical (1.Rp.____, 6.TB, 8.Tidak tahu, 9.Missing)
  - `cig04b`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#12 Bulan terakhir — numeric
  - `cig04tyoth`: Jenis tunjangan lainnya — string

#### c_ig06.dta
- **Description**: Survey Data: Module C, Section IG part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig06type`: Jenis pendapatan dari sekolah ini — string
  - `cig06ax`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini? #Bulan lalu#option — categorical (1.Ada, 6.TB, 8.TT)
  - `cig06a`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini? #Bulan lalu — numeric
  - `cig06bx`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini? #12 Bulan terakhir#op — categorical (1.Ada, 6.TB, 8.TT, 9.Missing)
  - `cig06b`: Berapa pendapatan yang didapat Ibu/Bapak dari sekolah ini? #12 Bulan terakhir — numeric

#### c_ig08.dta
- **Description**: Survey Data: Module C, Section IG part 5
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig08type`: Jenis Tunjangan — string
  - `cig08ax`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#Bulan lalu#option — categorical (1.Ada, 6.TB, 8.TT, 9.Missing)
  - `cig08a`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#Bulan lalu — numeric
  - `cig08bx`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#12 Bulan terakhir#option — categorical (1.Ada, 6.TB, 8.TT, 9.Missing)
  - `cig08b`: Tunjangan apa saja yang diterima oleh Ibu/Bapak?#12 Bulan terakhir — numeric
  - `cig08tyoth`: Jenis Tunjangan lainnya — string

#### c_ig09.dta
- **Description**: Survey Data: Module C, Section IG part 6
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig09type`: Jenis gaji dan tunjangan — string
  - `cig09`: Sumber Gaji dan Tunjangan — categorical (1.Pusat, 2.Provinsi, 3.Kabupaten, 5.Lainnya, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `cig09oth`: Sumber Gaji dan Tunjangan#others — string
  - `cig10mth`: Mulai Menerima Gaji dan Tunjangan#Bulan — numeric
  - `cig10yr`: Mulai Menerima Gaji dan Tunjangan#Tahun — numeric
  - `cig11`: Frekuensi Penerimaan — categorical (1.Bulanan, 2.Triwulan, 3.Enam bulanan, 4.Tahunan, 5.Lainnya, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `cig11oth`: Frekuensi Penerimaan #others — string
  - `cig12`: Apakah tunjangan diterima secara utuh? — categorical (1.Ya, 2.Tidak,dibagi dengan guru lain, 3.Tidak, dibagi dengan kepala sekolah, 4.Tidak, terkena potongan oleh dinas terkait, 5.Lainnya, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `cig12oth`: Apakah tunjangan diterima secara utuh?#others — string
  - `cig13`: Bagaimana metode penerimaannya? — categorical (1.Transfer rekening, 2.Tunai dari sekolah, 3.Tunai dari kantor di luar sekolah, 5.Lainnya, 6.Tidak berlaku, 9.Missing)
  - `cig13oth`: Bagaimana metode penerimaannya?#others — string
  - `cig14`: Apakah sering terlambat? — categorical (1.Ya, 2.Tidak pernah terlambat, 6.Tidak berlaku, 9.Missing)
  - `cig09tyoth`: Jenis gaji dan tunjangan lainnya — string

#### c_ig15.dta
- **Description**: Survey Data: Module C, Section IG part 7
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig15type`: Apakah Ibu/Bapak menerima  [ — string
  - `cig15a`: Apakah Ibu/Bapak menerima  [ — categorical (1.Ya, 2.Ya sebagian, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `cig15b`: Apakah Ibu/Bapak menerima  [ — categorical (1.Ya, 2.Ya sebagian, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `cig15c`: Apakah Ibu/Bapak menerima  [ — categorical (1.Ya, 2.Ya sebagian, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)

#### c_ig24.dta
- **Description**: Survey Data: Module C, Section IG part 8
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cig24type`: CIG24TYPE — string
  - `cig24`: CIG24 — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `cig25`: CIG25 — numeric
  - `cig24tyoth`: CIG24TYOTH — string

#### c_ir.dta
- **Description**: Survey Data: Module C, Section IR
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cir02`: TULISKAN JENIS KELAMIN RESPONDEN — categorical (1.Laki-laki, 3.Perempuan)
  - `cir03`: Berapa usia Ibu/Bapak? — numeric
  - `cir04`: Apakah Agama yang Ibu/Bapak anut? — categorical (3.      Hindu, 4.      Protestan, 5.      Katolik, 6.      Islam)
  - `cir04oth`: Apakah Agama yang Ibu/Bapak anut?#others — string
  - `cir05`: Apa status perkawinan Ibu/Bapak? — categorical (1.Belum Menikah, 2.Menikah, 3.Cerai Hidup, 4.Cerai mati, 5.Berpisah)
  - `cir05oth`: Apa status perkawinan Ibu/Bapak? #others — string
  - `cir06`: Apa hubungan Ibu/Bapak terhadap Kepala Rumah Tangga? — categorical (1.Kepala rumah tangga, 2.Suami/istri, 3.Anak, 4.Keluarga lain, 5.Menantu, 6.Cucu, 7.Orangtua, 95.Lainnya)
  - `cir06oth`: Apa hubungan Ibu/Bapak terhadap Kepala Rumah Tangga?#others — string
  - `cir07`: Pendidikan tertinggi yang ditamatkan oleh Ibu/Bapak — categorical (1.SMA/SMK/MA, 2.Diploma I/II, 3.Diploma III/sarjana muda, 4.Diploma IV/S1, 5.Pascasarjana, 95.Lainnya)
  - `cir07oth`: Pendidikan tertinggi yang ditamatkan oleh Ibu/Bapak#others — string
  - `cir08`: Apakah pendidikan tertinggi Ibu/Bapak berasal dari jurusan kependidikan? — categorical (1.Ya, 3.Tidak)
  - `cir09mth`: Kapan pertama kali Ibu/Bapak mulai mengajar/menjadi guru?#Bulan — numeric
  - `cir09yr`: Kapan pertama kali Ibu/Bapak mulai mengajar/menjadi guru?#Tahun — numeric
  - `cir10mth`: Kapan Ibu/Bapak mulai bertugas/mengajar di sekolah ini?#Bulan — numeric
  - `cir10yr`: Kapan Ibu/Bapak mulai bertugas/mengajar di sekolah ini?#Tahun — numeric
  - `cir11`: Siapakah yang menugaskan Ibu/Bapak sebagai Guru di sekolah ini? — categorical (1.Departemen/Dinas pendidikan nasional, 2.Departemen agama, 3.Bupati/walikota, 4.Gubernur, 5.Yayasan, 6.Kepala sekola, 95.Lainnya)
  - `cir11oth`: Siapakah yang menugaskan Ibu/Bapak sebagai Guru di sekolah ini?#others — string
  - `cir12`: Apa status kepegawaian Ibu/Bapak saat ini? — categorical (1.Guru Tetap PNS/CPNS, 2.Guru tetap yayasan, 3.Guru tidak tetap yayasan, 4.Guru kontrak provinsi, 5.Guru kontrak kabupaten, 6.Guru honorer sekolah, 7.Guru honorer masyarakat, 95.Lainnya)
  - `cir12oth`: Apa status kepegawaian Ibu/Bapak saat ini?#others — string
  - `cir13`: Apakah golongan PNS Ibu/Bapak? — string
  - `cir14mth`: Kapan terakhir Ibu/Bapak mendapat kenaikan golongan?#bulan — numeric
  - `cir14yr`: Kapan terakhir Ibu/Bapak mendapat kenaikan golongan?#Tahun — numeric
  - `cir15`: Berapa sering Ibu/Bapak mendapatkan kenaikan golongan? — categorical (1.Setiap tahun, 2.Setiap 2-3 tahun, 3.Setiap 4-5 tahun, 5.Lainnya, 6.Tidak berlaku, 8.Tidak tahu)
  - `cir15oth`: Berapa sering Ibu/Bapak mendapatkan kenaikan golongan?#others — string
  - `cir16x`: Berapakah nomor NUPTK Ibu/Bapak? #option — categorical (1.Ya, 6.Belum memiliki NUPTK, 9.Missing)
  - `cir17`: Apakah Ibu/Bapak sudah menerima sertifikasi Guru? — categorical (1.Sudah bersertifikat, 2.Belum bersertifikat, 3.Sudah bersertifikat namun masih menunggu SK)
  - `cir18mth`: Sejak kapan Ibu/Bapak telah mendapatkan sertifikat tersebut?#Bulan — numeric
  - `cir18yr`: Sejak kapan Ibu/Bapak telah mendapatkan sertifikat tersebut?#Tahun — numeric
  - `cir19`: Dimana tempat kelahiran  Ibu/Bapak? — categorical (1.  Di desa yang sama dengan lokasi sekolah, 2. Di desa yang berbeda dengan lokasi sekolah, namun masih dalam satu kecamatan, 3. Di kecamatan yang berbeda dengan lokasi sekolah, namun masih dalam satu kabupaten, 4. Di kabupaten yang berbeda dengan lokasi sekolah, namun masih dalam satu propinsi, 5.  Propinsi lain, 9.Missing)
  - `cir195`: Dimana tempat kelahiran  Ibu/Bapak?#propinsi lain — string
  - `cir196`: Dimana tempat kelahiran  Ibu/Bapak?#negara lain — string
  - `cir24`: PILIH TEMPAT TINGGAL YANG FREKUENSINYA PALING SERING DITEMPATI/DIKUNJUNGI — categorical (1.  TEMPAT TINGGAL 1, 2.  TEMPAT TINGGAL 2, 3.  TEMPAT TINGGAL 3)
  - `cir25`: Dalam 10 hari terakhir , dimanakah Ibu/Bapak bertempat tinggal? — categorical (1.  TEMPAT TINGGAL 1, 2.  TEMPAT TINGGAL 2, 3.  TEMPAT TINGGAL 3)
  - `cir26x`: Sejak kapan Ibu/Bapak mulai tinggal di [IR24]?#option — categorical (1.Tahu)
  - `cir26`: Sejak kapan Ibu/Bapak mulai tinggal di [IR24]? — numeric
  - `cir27`: Apakah Istri/Suami Ibu/Bapak berada di [IR24]? — categorical (1.Ya, 3.Tidak, 6.Belum memiliki istri)
  - `cir28`: Berapa banyak anak Ibu/Bapak yang masih hidup ? — numeric
  - `cir29x`: Berapa banyak anak Ibu/Bapak yang tinggal bersama?#option — string
  - `cir29a`: Berapa banyak anak Ibu/Bapak yang tinggal bersama?#A.0-3 Tahun — numeric
  - `cir29b`: Berapa banyak anak Ibu/Bapak yang tinggal bersama?#B.4-6 Tahun — numeric
  - `cir29c`: Berapa banyak anak Ibu/Bapak yang tinggal bersama?#C.7-12 Tahun — numeric
  - `cir29d`: Berapa banyak anak Ibu/Bapak yang tinggal bersama?#D.13-18 Tahun — numeric
  - `cir29e`: Berapa banyak anak Ibu/Bapak yang tinggal bersama?#E.>18 Tahun — numeric
  - `cir30`: Berapa banyak orang yang tinggal di [IR24]? — numeric
  - `cir31`: Apa alat transportasi yang digunakan oleh Ibu/Bapak dari [IR24] menuju ke sekola — string
  - `cir31oth`: Apa alat transportasi yang digunakan oleh Ibu/Bapak dari [IR24] menuju ke sekola — string
  - `cir32x`: Kira-kira, berapa jarak dari [IR24] Ibu/Bapak ke sekolah ini?#option — categorical (1.Tahu, 8.Tidak tahu)
  - `cir32`: Kira-kira, berapa jarak dari [IR24] Ibu/Bapak ke sekolah ini? — numeric
  - `cir33x`: Rata-rata, berapa lama perjalanan?#option — categorical (1.Tahu)
  - `cir33hr`: Rata-rata, berapa lama perjalanan?#jam — numeric
  - `cir33mnt`: Rata-rata, berapa lama perjalanan?#menit — numeric
  - `cir34x`: Rata-rata, berapa biaya transportasi yang dikeluarkan sekali jalan dari [IR24] k — categorical (1.Tahu, 8.Tidak tahu)
  - `cir34`: Rata-rata, berapa biaya transportasi yang dikeluarkan sekali jalan dari [IR24] k — string
  - `cir35`: Seberapa Ibu/Bapak menguasai bahasa yang dipakai oleh sebagian besar masyarakat — categorical (1.Tidak lancar, 2.Kurang lancar, 3.Cukup lancar, 4.Lancar, 5.Sangat lancar, 8.Tidak tahu)
  - `cir36`: Apakah saat ini Ibu/Bapak terlibat aktif atau bekerja di organisasi kemasyarakat — categorical (1.Ya, 3.Tidak, 9.Missing)

#### c_ir20.dta
- **Description**: Survey Data: Module C, Section IR part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cir20type`: Tempat tinggal ke-... — string
  - `cir20`: Dimana biasanya Ibu/Bapak tinggal dalam setahun terakhir? — categorical (1. Di desa yang sama dengan lokasi sekolah, 2. Di desa yang berbeda dengan lokasi sekolah, namun masih dalam satu kecamatan, 3. Di kecamatan yang berbeda dengan lokasi sekolah, namun masih dalam satu kabupaten, 4. Di kabupaten yang berbeda dengan lokasi sekolah, namun masih dalam satu propinsi, 5. Propinsi lain)
  - `cir205`: CDimana biasanya Ibu/Bapak tinggal dalam setahun terakhir?#propinsi lain — string
  - `cir206`: Dimana biasanya Ibu/Bapak tinggal dalam setahun terakhir?#negara lain — string
  - `cir21`: Apa alasan Ibu/Bapak bertempat tinggal  di [IR20]? — string
  - `cir21oth`: Apa alasan Ibu/Bapak bertempat tinggal  di [IR20]?#others — string
  - `cir22`: Dalam setahun terakhir, berapa sering Ibu/Bapak tinggal di [IR20]? — numeric
  - `cir22x`: Dalam setahun terakhir, berapa sering Ibu/Bapak tinggal di [IR20]? #satuan — categorical (1.Hari, 2.Minggu, 3.Dua Minggu, 4.Bulan, 5.3 Bulan, 6.6 Bulan, 7.Tahun, 8.Tidak tahu, 9.Missing)
  - `cir23`: Dalam setahun terakhir, apakah selain [IR20], Ibu/Bapak tinggal/berkunjung selam — numeric
  - `cir23num`: Dummy — numeric

#### c_ir37.dta
- **Description**: Survey Data: Module C, Section IR part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cir37type`: Jenis lembaga masyarakat — string
  - `cir37`: Apakah Ibu/Bapak aktif di [...]?: — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `cir38`: Apakah [...] berada di desa/kampung tempat sekolah berada? — categorical (1.Ya, 3.Tidak)
  - `cir37tyoth`: Jenis lembaga masyarakat lainnya — string

#### c_kb.dta
- **Description**: Survey Data: Module C, Section KB
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckb01`: Apakah peran utama Ibu/Bapak di sekolah ini? — categorical (1.Guru kelas/umum, 2.Guru mata pelajaran khusus, 3.Guru bimbingan konseling, 5.Lainnya)
  - `ckb01oth`: Apakah peran utama Ibu/Bapak di sekolah ini?#others — string
  - `ckb02`: Di kelas berapa saja Ibu/Bapak mengajar? — string
  - `ckb03`: Mata pelajaran apa saja yang Ibu/Bapak ajarkan? — string
  - `ckb03oth`: Mata pelajaran apa saja yang Ibu/Bapak ajarkan?#others — string
  - `ckb04`: Kurikulum apa yang Ibu/Bapak gunakan dalam mengajarkan pelajaran di kelas ? — string
  - `ckb05`: Bahasa utama yang Ibu/Bapak gunakan pada keseluruhan/sebagian besar kegiatan bel — categorical (1.Indonesia, 2.Melayu, 5.Manggarai, 7.Dayak, 95.Lainnya)
  - `ckb05oth`: Bahasa utama yang Ibu/Bapak gunakan pada keseluruhan/sebagian besar kegiatan bel — string
  - `ckb06`: Bahasa lain apa yang Ibu/Bapak juga gunakan pada kegiatan belajar mengajar di ke — string
  - `ckb06oth`: Bahasa lain apa yang Ibu/Bapak juga gunakan pada kegiatan belajar mengajar di ke — string
  - `ckb07`: Apakah Ibu/Bapak memiliki jabatan/peran/tugas tambahan di sekolah ini? — categorical (1.Ya, 3.Tidak)
  - `ckb08`: Apa jabatan/peran/tugas tambahan tersebut? — string
  - `ckb08oth`: Apa jabatan/peran/tugas tambahan tersebut?#others — string
  - `ckb09a`: Di berapa sekolah Negeri saat ini Ibu/Bapak mengajar (termasuk sekolah ini) ? — numeric
  - `ckb09b`: Di berapa sekolah Swasta saat ini Ibu/Bapak mengajar (termasuk sekolah ini) ? — numeric
  - `ckb10a`: Secara keseluruhan selama menjadi guru, di berapa sekolah Negeri Ibu/Bapak  pern — numeric
  - `ckb10b`: Secara keseluruhan selama menjadi guru, di berapa sekolah Swasta Ibu/Bapak  pern — numeric
  - `ckb11x`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#opt — string
  - `ckb11a`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `ckb11b`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `ckb11c`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `ckb11d`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `ckb11e`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `ckb11f`: Berapa jam pelajaran Ibu/Bapak dijadwalkan mengajar dan di kelas mana saja ?#kel — numeric
  - `ckb12x`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#option — string
  - `ckb12a`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 1 — numeric
  - `ckb12b`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 2 — numeric
  - `ckb12c`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 3 — numeric
  - `ckb12d`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 4 — numeric
  - `ckb12e`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 5 — numeric
  - `ckb12f`: Berapa jam pelajaran Ibu/Bapak mengajar dan di kelas mana saja ?#kelas 6 — numeric
  - `ckb15`: Apakah Ibu/Bapak pernah memperoleh penghargaan / tanda jasa selama bertugas seba — categorical (1.Pernah, 3.Tidak pernah, 9.Missing)
  - `ckb16`: Jenis penghargaan / tanda jasa apa saja yang pernah Ibu/Bapak peroleh? — string
  - `ckb16oth`: Jenis penghargaan / tanda jasa apa saja yang pernah Ibu/Bapak peroleh?#others — string
  - `ckb17`: Berapa jumlah murid di kelas yang Ibu/Bapak ajar? — numeric
  - `ckb18`: Berapa rata-rata jumlah murid yang hadir di kelas yang Ibu/Bapak pegang setiap h — numeric
  - `ckb19`: Apakah ada yang melakukan pengawasan/pemantauan saat Ibu/Bapak sedang mengajar? — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `ckb20ax`: Pada bulan apa biasanya para siswa di sekolah ini menghadapi ulangan umum [ — categorical (1.Ada, 6.Tidak berlaku, 8.Tidak tahu)
  - `ckb20a`: Pada bulan apa biasanya para siswa di sekolah ini menghadapi ulangan umum [ — numeric
  - `ckb20bx`: Pada bulan apa biasanya para siswa di sekolah ini menghadapi ulangan umum [ — categorical (1.Ada, 6.Tidak berlaku, 8.Tidak tahu)
  - `ckb20b`: Pada bulan apa biasanya para siswa di sekolah ini menghadapi ulangan umum [ — numeric
  - `ckb21`: APAKAH RESPONDEN ADALAH GURU KELAS ? — categorical (1.Ya, 3.Tidak)
  - `ckb22`: Apakah Ibu/Bapak dapat menyebutkan nama 3 murid paling berprestasi pada kelas ya — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `ckb231id`: Sebutkan nama lengkap 3 murid paling berprestasi pada kelas yang Ibu/Bapak terse — string
  - `ckb232id`: Sebutkan nama lengkap 3 murid paling berprestasi pada kelas yang Ibu/Bapak terse — string
  - `ckb233id`: Sebutkan nama lengkap 3 murid paling berprestasi pada kelas yang Ibu/Bapak terse — string
  - `ckb24`: Apakah Ibu/Bapak dapat menyebutkan nama 3 murid paling tidak berprestasi pada ke — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `ckb251id`: Sebutkan nama lengkap 3 murid paling tidak berprestasi pada kelas yang Ibu/Bapak — string
  - `ckb252id`: Sebutkan nama lengkap 3 murid paling tidak berprestasi pada kelas yang Ibu/Bapak — string
  - `ckb253id`: Sebutkan nama lengkap 3 murid paling tidak berprestasi pada kelas yang Ibu/Bapak — string
  - `ckb26`: Berapa kali ujian yang sudah Ibu/Bapak lakukan selama tahun ajaran 2016/2017? — numeric
  - `ckb27`: Seberapa sering Ibu/Bapak memberikan pekerjaan rumah atau tugas kepada siswa? — categorical (1.Setiap hari, 2.Setiap pertemuan, 3.2-3 kali seminggu, 4.Sekali seminggu, 5.2-3 kali sebulan, 6.Sekali sebulan, 7.Kurang dari sekali sebulan, 95.Lainnya)
  - `ckb27oth`: Seberapa sering Ibu/Bapak memberikan pekerjaan rumah atau tugas kepada siswa?#ot — string
  - `ckb28`: Berapa persen dari keseluruhan pekerjaan rumah atau tugas siswa yang biasanya Ib — numeric
  - `ckb29`: Apa yang Ibu/Bapak lakukan terhadap siswa yang tidak memahami pelajaran ...? — string
  - `ckb29oth`: Apa yang Ibu/Bapak lakukan terhadap siswa yang tidak memahami pelajaran ...?#oth — string
  - `ckb30`: Apa yang Ibu/Bapak biasa lakukan untuk memotivasi peningkatan kemampuan siswa? — string
  - `ckb30oth`: Apa yang Ibu/Bapak biasa lakukan untuk memotivasi peningkatan kemampuan siswa?#o — string
  - `ckb31a`: Menurut Ibu/Bapak, kira-kira berapa persen yang akan Berhasil tamat SD? — numeric
  - `ckb31b`: Menurut Ibu/Bapak, kira-kira berapa persen yang akan Melanjutkan sekolah sampai — numeric
  - `ckb31c`: Menurut Ibu/Bapak, kira-kira berapa persen yang akan Melanjutkan sekolah sampai — numeric
  - `ckb31xa`: Menurut Ibu/Bapak, kira-kira berapa persen yang akan berhasil tamat SD?#option — categorical (1.Ada, 8.Tidak tahu)
  - `ckb31xb`: Menurut Ibu/Bapak, kira-kira berapa persen yang akan Melanjutkan sekolah sampai — categorical (1.Ada, 8.Tidak tahu)
  - `ckb31xc`: Menurut Ibu/Bapak, kira-kira berapa persen yang akan Melanjutkan sekolah sampai — categorical (1.Ada, 8.Tidak tahu)

#### c_kb13.dta
- **Description**: Survey Data: Module C, Section KB part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckb13type`: Berapa rata-rata jam per minggu (saat hari kerja berlangsung) selama tahun ajara — string
  - `ckb131`: 1. Menyiapkan Materi Pembelajaran (menyiapkan Rencana Pelaksanaan Pembelajaran ( — numeric
  - `ckb132`: 2.     Melaksanakan Pembelajaran — numeric
  - `ckb133`: 3.     Menilai Hasil Pembelajaran (ulangan harian, pr) — numeric
  - `ckb134`: 4.     Membimbing dan Melatih Peserta Didik — numeric
  - `ckb135`: 5.     Membimbing dan Melatih Peserta Didik — numeric
  - `ckb141`: 1.     Menilai Hasil Pembelajaran — numeric
  - `ckb142`: 2.     Pengembangan diri — numeric
  - `ckb143`: 3.     Membuat publikasi ilmiah (karya tulis berupa laporan hasil penelitian) — numeric
  - `ckb144`: 4.     Membuat karya inovatif — numeric

#### c_kg.dta
- **Description**: Survey Data: Module C, Section KG
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckg01`: Kapan terakhir kali Ibu/Bapak mengikuti diklat/seminar/lokakarya pengajaran resm — categorical (1.Kurang dari 6 bulan yang lalu, 2.6-12 bulan lalu, 3.1-3 tahun yang lalu, 4.>3 tahun yang lalu, 5.Tidak pernah)
  - `ckg02`: Berapa hari Ibu/Bapak mengikuti kegiatan di [KG01] ? — numeric
  - `ckg03`: Pada saat apa kegiatan [KG01]  tersebut dilakukan? — categorical (1.Saat kegiatan belajar mengajar sedang berlangsung di sekolah, 2.Saat liburan kalender pendidikan/hari minggu/tanggal merah/sabtu (jika Sabtu sekolah diliburkan), 3.Pada hari kerja, namun bukan pada jam belajar mengajar (termasuk di luar jam mengajar), 8.Tidak tahu)
  - `ckg04`: Apa yang Ibu/Bapak lakukan terhadap kelas yang Ibu/Bapak ajar ketika Ibu/Bapak/ — string
  - `ckg04oth`: Apa yang Ibu/Bapak lakukan terhadap kelas yang Ibu/Bapak ajar ketika Ibu/Bapak/ — string
  - `ckg05`: Biasanya, bagaimana Ibu/Bapak menerima gaji? — string
  - `ckg05oth`: Biasanya, bagaimana Ibu/Bapak menerima gaji?#others — string
  - `ckg06`: Siapakah yang biasa mengambil gaji dari tempat [KG05]? — string
  - `ckg06oth`: Siapakah yang biasa mengambil gaji dari tempat [KG05]?#others — string
  - `ckg07`: Apakah dalam upaya mengambil gaji tersebut [KG06] harus pergi ke luar desa tempa — categorical (1.Ya, 3.Tidak)
  - `ckg08`: Seberapa sering [KG06] pergi ke tempat tersebut? — categorical (1.Setiap bulan, 2.Setiap dua bulan, 3.Setiap tiga bulan, 4.Setiap empat bulan, 5.Setiap lima bulan, 95.Lainnya)
  - `ckg08oth`: Seberapa sering [KG06] pergi ke tempat tersebut?#others — string
  - `ckg09a`: Berapa jarak tempuh ke tempat tersebut? — numeric
  - `ckg09bdy`: Berapa waktu tempuh ke tempat tersebut?#hari — numeric
  - `ckg09bhr`: Berapa waktu tempuh ke tempat tersebut?#jam — numeric
  - `ckg09bbmnt`: Berapa waktu tempuh ke tempat tersebut?#menit — numeric
  - `ckg10`: Berapa rata-rata besar ongkos yang [KG06] keluarkan untuk mencapai tempat terseb — string
  - `ckg11`: Pada saat apa [KG06] mengambil gaji yang terakhir? — categorical (1.Saat kegiatan belajar mengajar sedang berlangsung di sekolah, 2.Saat liburan kalender pendidikan/hari minggu/tanggal merah/sabtu (jika Sabtu sekolah diliburkan), 3.Pada hari kerja, namun bukan pada jam belajar mengajar (termasuk di luar jam mengajar), 8.Tidak tahu)
  - `ckg12`: pakah Ibu/Bapak pernah berhalangan hadir mengajar selain karena mengikuti diklat — categorical (1.Pernah, 3.Tidak Pernah)
  - `ckg13`: Apa alasan Ibu/Bapak berhalangan hadir mengajar yang terakhir kali tersebut? — string
  - `ckg13oth`: Apa alasan Ibu/Bapak berhalangan hadir mengajar yang terakhir kali tersebut? #ot — string
  - `ckg14`: Kapan terakhir kali Ibu/Bapak berhalangan hadir mengajar karena alasan tersebut? — categorical (1.Seminggu terakhir, 2.Sebulan terakhir, 3.Enam bulan terakhir, 4.Setahun terakhir, 5.Lainnya)
  - `ckg14oth`: Kapan terakhir kali Ibu/Bapak berhalangan hadir mengajar karena alasan tersebut? — string
  - `ckg15`: Berapa hari Ibu/Bapak berhalangan hadir mengajar yang terakhir kali tersebut? — numeric
  - `ckg16`: Apa yang Ibu/Bapak lakukan ketika Ibu/Bapak berhalangan hadir mengajar tersebut? — string
  - `ckg16oth`: Apa yang Ibu/Bapak lakukan ketika Ibu/Bapak berhalangan hadir mengajar tersebut? — string
  - `ckg17`: Apakah guru pengganti tersebut sesuai dengan mata pelajaran atau kelas Ibu/Bapak — categorical (1.Ya, 3.Tidak, 8.Tidak tahu, 9.Missing)

#### c_kk01.dta
- **Description**: Survey Data: Module C, Section KK part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckk01`: Apakah Ibu/Bapak mengetahui akan adanya Komite Sekolah di sekolah ini? — categorical (1.Ya, 3.Tidak ada, 8.Tidak tahu, 9.Missing)
  - `ckk02x`: Kapan Komite Sekolah periode ini terbentuk?#others — categorical (1.Ya,ada, 8.Tidak tahu)
  - `ckk02mth`: Kapan Komite Sekolah periode ini terbentuk?#Bulan — numeric
  - `ckk02yr`: Kapan Komite Sekolah periode ini terbentuk?#Tahun — numeric
  - `ckk03`: Apakah Ibu/Bapak adalah anggota Komite Sekolah di sekolah ini? — categorical (1.Ya, 3.Tidak)
  - `ckk04x`: Apakah Ibu/Bapak mengetahui siapa Ketua Komite Sekolah di sekolah ini ?#option — categorical (1.Ya,nama, 2.Ya,tapi lupa, 3.Tidak mengetahui)
  - `ckk04`: Apakah Ibu/Bapak mengetahui siapa Ketua Komite Sekolah di sekolah ini ? — string
  - `ckk05`: Apakah Komite Sekolah pernah mengundang para guru ke pertemuan untuk mendiskusik — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ckk06`: Berapa kali pertemuan tersebut telah diadakan selama tahun ajaran 2015/2016? — numeric
  - `ckk07`: Apakah pertemuan tersebut juga mengundang Kepala Sekolah? — categorical (1.Ya, 3.Tidak)
  - `ckk08`: Apakah Komite pernah memberikan usul, pendapat, keluhan tentang perbaikan proses — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ckk09`: Apa usul, pendapat dan keluhan yang pernah diberikan Komite Sekolah? — string
  - `ckk09oth`: Apa usul, pendapat dan keluhan yang pernah diberikan Komite Sekolah?#others — string
  - `ckk10`: Apakah Komite Sekolah pernah memberikan usul, pendapat, keluhan tentang guru ter — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ckk11`: Bagaimana cara Komite Sekolah memberikan usul, pendapat dan keluhan tentang guru — string
  - `ckk11oth`: Bagaimana cara Komite Sekolah memberikan usul, pendapat dan keluhan tentang guru — string
  - `ckk12`: Seberapa besar partisipasi Komite Sekolah dalam memberikan usul, pendapat dan ke — categorical (1.Kecil, 2.Biasa saja, 3.Besar, 8.Tidak tahu)
  - `ckk13`: Bagaimana kerja sama antara Kepala Sekolah dan Ketua Komite untuk kepentingan ku — numeric

#### c_kp.dta
- **Description**: Survey Data: Module C, Section KP
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckp01x`: Berapa kali sekolah mengadakan rapat internal selama  tahun ajaran 2015/2016?#op — categorical (1.Ada, 3.Tidak ada rapat internal, 8.Tidak tahu)
  - `ckp01`: Berapa kali sekolah mengadakan rapat internal selama  tahun ajaran 2015/2016? — numeric
  - `ckp02`: Apakah selama tahun ajaran 2015/2016, rapat internal tersebut dilakukan secara r — categorical (1.Ya, 3.Tidak)
  - `ckp03mth`: Kapan terakhir kali sekolah mengadakan rapat internal ?#Bulan — numeric
  - `ckp03yr`: Kapan terakhir kali sekolah mengadakan rapat internal ?#Tahun — numeric
  - `ckp04`: Masalah apa saja yang disampaikan/ditanyakan/diusulkan oleh guru dalam rapat int — string
  - `ckp04oth`: Masalah apa saja yang disampaikan/ditanyakan/diusulkan oleh guru dalam rapat int — string
  - `ckp05`: Apakah para guru dilibatkan dalam menyusun dan menentukan program sekolah atau R — categorical (1.Ya,seluruhnya, 2.Ya,sebagian saja, 3.Tidak sama sekali, 6.Belum ada, 9.Missing)
  - `ckp10`: Secara umum, bagaimana tingkat kepuasan Ibu/Bapak terhadap pekerjaan Ibu/Bapak s — categorical (1.Sangat tidak puas, 2.Tidak puas, 3.Puas, 4.Sangat puas, 9.Missing)
  - `ckp13`: Siapa yang biasanya memiliki inisiatif untuk melakukan pertemuan formal di atas? — categorical (1.      Selalu Ibu/Bapak/Saudara yang berinisiatif, 2.      Bergantian antara Ibu/Bapak/Saudara dengan orang tua siswa, 3.      Selalu orang tua siswa, 4.Undangan rapat sekolah, 5.Lainnya, 6.Tidak berlaku, 9.Missing)
  - `ckp13oth`: Siapa yang biasanya memiliki inisiatif untuk melakukan pertemuan formal di atas? — string
  - `ckp14`: Dalam satu bulan terakhir, berapa jumlah orang tua siswa yang mengajak bertemu? — numeric
  - `ckp15`: Seberapa besar keterlibatan orang tua dalam pendidikan siswa di sekolah ini saat — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik, 9.Missing)
  - `ckp16`: Seberapa besar keinginan orang tua untuk lebih terlibat dalam pendidikan siswa m — categorical (1.Sangat kurang, 2.Kurang, 3.Baik, 4.Sangat baik, 9.Missing)
  - `ckp17`: Umumnya orang tua siswa di kelas Ibu/Bapak ini mampu membantu siswa menjadi lebi — categorical (1.Ya,sangat membantu, 2.Ya,biasa saja, 3.Tidak, 9.Missing)

#### c_kp06.dta
- **Description**: Survey Data: Module C, Section KP part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckp06type`: Hal-hal yang dialami — string
  - `ckp06`: Apakah Ibu/Bapak mengalami [ — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `ckp07`: Seberapa besar hal [.....] tersebut mempengaruhi kinerja Ibu/Bapak sebagai guru — categorical (1.Tidak berpengaruh, 2.      Sedikit berpengaruh, 3.      Berpengaruh, 4.      Sangat berpengaruh, 6.      Tidak Berlaku)

#### c_kp08.dta
- **Description**: Survey Data: Module C, Section KP part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckp08type`: Pihak-pihak tertentu — string
  - `ckp08`: Menurut Ibu/Bapak, apakah [...] bertanggung jawab untuk mendidik anak-anak di de — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `ckp09`: Apa tanggung jawab terbesar [...] dalam pendidikan anak-anak di desa ini? — categorical (1.      Pendidikan moral dan perilaku, 2.      Hal-hal praktis sehari-hari, 3.      Pengetahuan umum/pelajaran sekolah, 4.      Pendidikan agama, 5.Lainnya, 8.Tidak tahu)
  - `ckp09oth`: Apa tanggung jawab terbesar [...] dalam pendidikan anak-anak di desa ini?#others — string
  - `ckp08tyoth`: Pihak-pihak tertentu#others — string

#### c_kp11.dta
- **Description**: Survey Data: Module C, Section KP part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `ckp11type`: Pertemuan pertemuan tertentu — string
  - `ckp11`: Apakah Ibu/Bapak pernah bertemu secara pribadi dengan orang tua siswa untuk mend — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `ckp12`: Dalam tiga bulan terakhir, berapa kali pertemuan tersebut berlangsung? — numeric

#### c_lk.dta
- **Description**: Survey Data: Module C, Section LK
- **Cases**: 235
- **Variables**: 8
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `clk01cd`: Code Propinsi — numeric
  - `clk02cd`: Code Kabupaten/Kota — numeric
  - `clk03cd`: Code Kecamatan — numeric
  - `clk04cd`: Code Kel/Desa — numeric
  - `clk08`: Telepon — categorical (6. Tidak ada)
  - `clk09`: hp — categorical (1. Handphone, 6. Tidak ada)

#### c_me.dta
- **Description**: Survey Data: Module C, Section ME
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cme01`: Apakah Kepala Sekolah/ PJS resmi melakukan evaluasi atas kinerja guru selain SKP — categorical (1.Ya, 3.Tidak, 8.Tidak tahu, 9.Missing)
  - `cme02`: Seberapa penting hasil evaluasi Kepala Sekolah/PJS resmi tersebut bagi karir Ibu — categorical (1.Tidak penting, 2.Kurang penting, 3.Penting, 4.Sangat penting)
  - `cme03`: Apakah evaluasi tersebut dilakukan secara rutin? — categorical (1.Ya, 3.Tidak)
  - `cme04`: Setiap berapa bulan sekali evaluasi tersebut dilakukan? — numeric
  - `cme05`: Apa saja kriteria penilaian evaluasi guru tersebut? — string
  - `cme05oth`: Apa saja kriteria penilaian evaluasi guru tersebut?#others — string
  - `cme06`: Apakah Ibu/Bapak pernah menerima hasil evaluasi tersebut? — categorical (1.Ya, 3.Tidak)
  - `cme07mth`: Kapan terakhir kali Ibu/Bapak mendapatkan hasil evaluasi tersebut dari Kepala Se — numeric
  - `cme07yr`: Kapan terakhir kali Ibu/Bapak mendapatkan hasil evaluasi tersebut dari Kepala Se — numeric
  - `cme08`: Apakah Kepala Sekolah/PJS resmi menjelaskan alasan di balik hasil evaluasi terse — categorical (1.Ya, 3.Tidak)
  - `cme09`: Apakah Ibu/Bapak pernah meminta penjelasan kepada Kepala Sekolah/PJS resmi atas — categorical (1.Ya, 3.Tidak)
  - `cme10`: Apakah Kepala Sekolah/PJS resmi memberikan tanggapan? — categorical (1.Ya,memuaskan, 2.Ya,tidak memuaskan, 3.Tidak menanggapi)
  - `cme11`: Menurut Ibu/Bapak, apakah hasil evaluasi tersebut yang Ibu/Bapak terima cukup ad — categorical (1.Ya, 3.Tidak)
  - `cme12`: Apakah Ibu/Bapak mengetahui hasil hasil evaluasi tersebut atas guru-guru lainnya — categorical (1.Ya, 3.Tidak)
  - `cme13`: Darimana Ibu/Bapak mengetahui hasil penilaian guru-guru lainnya tersebut? — string
  - `cme13oth`: Darimana Ibu/Bapak mengetahui hasil penilaian guru-guru lainnya tersebut?#others — string
  - `cme14`: Apa yang dilakukan oleh Kepala Sekolah/PJS resmi terhadap para guru yang kinerja — string
  - `cme14oth`: Apa yang dilakukan oleh Kepala Sekolah/PJS resmi terhadap para guru yang kinerja — string
  - `cme15`: Apa yang dilakukan oleh Kepala Sekolah/PJS resmi terhadap para guru yang kinerja — string
  - `cme15oth`: Apa yang dilakukan oleh Kepala Sekolah/PJS resmi terhadap para guru yang kinerja — string
  - `cme16`: Apakah Ibu/Bapak pernah mendapat peringatan dari Kepala Sekolah/PJS resmi? — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `cme17`: Bagaimana cara Kepala Sekolah/PJS resmi memberi peringatan kepada Ibu/Bapak? — string
  - `cme17oth`: Bagaimana cara Kepala Sekolah/PJS resmi memberi peringatan kepada Ibu/Bapak?#oth — string
  - `cme18`: Mengapa Ibu/Bapak mendapat peringatan dari Kepala Sekolah/PJS resmi? — string
  - `cme18oth`: Mengapa Ibu/Bapak mendapat peringatan dari Kepala Sekolah/PJS resmi?#others — string

#### c_pk.dta
- **Description**: Survey Data: Module C, Section PK
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: New Teacher ID — string
  - `cea`: Village ID — string
  - `cscid`: school id — string
  - `cid`: Teacher ID — string
  - `cpk01`: Seberapa puas Ibu/Bapak dengan penghargaan pemerintah pusat (Kemendikbut) terhad — categorical (1.Sangat tidak puas, 2., 3, 4., 5., 6., 7.Sangat Puas, 9.Missing)
  - `cpk02`: Seberapa puas Ibu/Bapak dengan kinerja pemerintah pusat (Kemendikbut) dalam meng — categorical (1.Sangat tidak puas, 2., 3, 4., 5., 6., 7.Sangat Puas, 9.Missing)
  - `cpk03`: Seberapa puas Ibu/Bapak dengan penghargaan Dinas Pendidikan Kabupaten terhadap p — categorical (1.Sangat tidak puas, 2., 3, 4., 5., 6., 7.Sangat Puas, 9.Missing)
  - `cpk04`: Seberapa puas Ibu/Bapak dengan kinerja Dinas Pendidikan Kabupaten dalam mengorga — categorical (1.Sangat tidak puas, 2., 3, 4., 5., 6., 7.Sangat Puas, 9.Missing)
  - `cpk05`: Seberapa puas Ibu/Bapak dengan penghargaan masyarakat sekitar sekolah terhadap p — categorical (1.Sangat tidak puas, 2., 3, 4., 5., 6., 7.Sangat Puas, 9.Missing)
  - `cpk06`: Seberapa puas Ibu/Bapak dengan kinerja pemerintah dan masyarakat desa dalam memb — categorical (1.Sangat tidak puas, 2., 3, 4., 5., 6., 7.Sangat Puas, 9.Missing)
  - `cpk07`: Seberapa puas Ibu/Bapak dengan besaran gaji/honor yang diperoleh sebagai guru di — categorical (1.Sangat tidak puas, 2., 3, 4., 5., 6., 7.Sangat Puas, 9.Missing)
  - `cpk08`: Besaran gaji/honor yang Ibu/Bapak terima dari bekerja sebagai guru SD seharusnya — categorical (1.Jauh lebih rendah, 2.Lebih rendah, 3.Sama seperti sekarang, 4.Lebih tinggi, 5.Jauh lebih tinggi, 9.Missing)


### Module D: [Module D Description]

#### d_cov.dta
- **Description**: Survey Data: Module D, Section Cover
- **Cases**: 235
- **Variables**: 40
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID Sekolah — string
  - `dchildid`: ID ANAK — string
  - `dcov01id`: ID RESPONDEN — numeric
  - `dcov01aid`: ID ANAK — string
  - `dcov01b`: HUbungan — categorical (1.Bapak kandung, 2.Ibu kandung, 3.Bapak tiri, 4.Ibu tiri, 5.Wali murid, 6.Suami istri dari wali murid)
  - `dcov01both`: hubungan — string
  - `dcov01c`: Tinggal — categorical (1.Ya, 3.Tidak)
  - `dcov02a1`: Code Pewawancara — string
  - `dcov02b1`: Code Editor — string
  - `dcov02c1`: Code Supervisor — string
  - `dtk`: Total Kunjungan — numeric
  - `dcov03a_1`: Tanggal Kunjungan 1 — numeric
  - `dcov03b_1`: Bulan Kunjungan 1 — numeric
  - `dcov03c_1`: Tahun Kunjungan 1 — numeric
  - `dcov04a_1`: Jam mulai kunjungan 1 — numeric
  - `dcov04b_1`: Menit mulai kunjungan 1 — numeric
  - `dcov04c_1`: Jam selesai kunjungan 1 — numeric
  - `dcov04d_1`: Menit selesai kunjungan 1 — numeric
  - `dcov05_1`: Hasil kunjungan 1 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `dcov06_1`: Alasan untuk COV05=3 kunjungan 1 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `dcov03a_2`: Tanggal Kunjungan 2 — numeric
  - `dcov03b_2`: Bulan Kunjungan 2 — numeric
  - `dcov03c_2`: Tahun Kunjungan 2 — numeric
  - `dcov04a_2`: Jam mulai kunjungan 2 — numeric
  - `dcov04b_2`: Menit mulai kunjungan 2 — numeric
  - `dcov04c_2`: Jam selesai kunjungan 2 — numeric
  - `dcov04d_2`: Menit selesai kunjungan 2 — numeric
  - `dcov05_2`: Hasil kunjungan 2 — categorical (1. Selesai)
  - `dcov06_2`: Alasan untuk COV05=3 kunjungan 2 — categorical (no labels)
  - `dcov03a_3`: Tanggal Kunjungan 3 — numeric
  - `dcov03b_3`: Bulan Kunjungan 3 — numeric
  - `dcov03c_3`: Tahun Kunjungan 3 — numeric
  - `dcov04a_3`: Jam mulai kunjungan 3 — numeric
  - `dcov04b_3`: Menit mulai kunjungan 3 — numeric
  - `dcov04c_3`: Jam selesai kunjungan 3 — numeric
  - `dcov04d_3`: Menit selesai kunjungan 3 — numeric
  - `dcov05_3`: Hasil kunjungan 3 — categorical (no labels)
  - `dcov06_3`: Alasan untuk COV05=3 kunjungan 3 — categorical (no labels)
  - `dcov06c`: Consent respondent — categorical (1.Ya, 3.Tidak)
  - `dcov07a`: Observasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `dcov07b`: Verifikasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `dcov08`: Pemeriksaan oleh Supervisor — categorical (1. Diperiksa tanpa kesalahan, 2. Diperiksa dan dikoreksi, 3. Tidak diperiksa,__, 9. Missing)
  - `dcov08_ot`: Lainnya,___ — string
  - `dcov09`: Pemeriksaan oleh Editor — categorical (1. Data dientri, tanpa kesalahan, 2. Data dientri dan dikoreksi)
  - `dcov09_ot`: Lainnya,___ — string
  - `result_dbl`: result of parent/household baseline — categorical (Interviewed)

#### d_cp.dta
- **Description**: Survey Data: Module D, Section CP part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dnote1`: Interview note — string
  - `dnote2`: Interview note — string
  - `dnote3`: Interview note — string
  - `dnote4`: Interview note — string
  - `dnote5`: Interview note — string
  - `dnote6`: Interview note — string
  - `dnote7`: Interview note — string
  - `dnote8`: Interview note — string
  - `dnote9`: Interview note — string
  - `dnote10`: Interview note — string
  - `dnote11`: Interview note — string
  - `dnote12`: Interview note — string
  - `dnote13`: Interview note — string
  - `dnote14`: Interview note — string
  - `dnote15`: Interview note — string

#### d_cp0.dta
- **Description**: Survey Data: Module D, Section CP part 2
- **Cases**: 235
- **Variables**: 15
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dcp01`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara? — categorical (11, 13, 14, 21, 22, 23, 24, 31, 32, 33, 34, 38, 41, 42, 43, 44, 48, 88)
  - `dcp01oth`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara?#others — string
  - `dcp02`: Bahasa lain apa yang digunakan? — string
  - `dcp02oth`: Bahasa lain apa yang digunakan?#others — string
  - `dcp03`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangs — string
  - `dcp03oth`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangs — string
  - `dcp04`: Bagaimana penilaian enumerator terhadap ketepatan jawaban responden? — categorical (no labels)

#### d_eo.dta
- **Description**: Survey Data: Module D, Section EO
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `deo04`: Menurut Ibu/Bapak apa saja masalah yang terkait dengan pendidikan di desa/lingku — string
  - `deo04oth`: Menurut Ibu/Bapak apa saja masalah yang terkait dengan pendidikan di desa/lingku — string
  - `deo05`: Bagaimana cara meningkatkan mutu pendidikan di desa/lingkungan ini? — string
  - `deo05oth`: Bagaimana cara meningkatkan mutu pendidikan di desa/lingkungan ini? #others — string
  - `deo06`: Apakah [NAMA ANAK SAMPEL] sudah bersekolah di [NAMA SEKOLAH SAMPEL] pada tahun a — categorical (1.Ya, 3.Tidak)
  - `deo16`: Menurut Ibu/Bapak kenapa [NAMA ANAK SAMPEL] sebaiknya bersekolah? — string
  - `deo16oth`: Menurut Ibu/Bapak kenapa [NAMA ANAK SAMPEL] sebaiknya bersekolah?#others — string
  - `deo17`: Apa yang Ibu/Bapak inginkan/tekankan sebaiknya dicapai oleh [NAMA ANAK SAMPEL] I — string
  - `deo17oth`: Apa yang Ibu/Bapak inginkan/tekankan sebaiknya dicapai oleh [NAMA ANAK SAMPEL] I — string
  - `deo18`: Apa yang akan Ibu/Bapak lakukan jika [NAMA ANAK SAMPEL] tidak naik kelas? — string
  - `deo18oth`: Apa yang akan Ibu/Bapak lakukan jika [NAMA ANAK SAMPEL] tidak naik kelas? #other — string
  - `deo19`: Menurut Ibu/Bapak kenapa [NAMA ANAK SAMPEL] sebaiknya naik kelas? — string
  - `deo19oth`: Menurut Ibu/Bapak kenapa [NAMA ANAK SAMPEL] sebaiknya naik kelas? #others — string
  - `deo20`: Bagaimanan tanggapan jika minta berhenti sekolah/ tidak melanjutkan ke jenjang s — string
  - `deo20oth`: Bagaimanan tanggapan jika minta berhenti sekolah/ tidak melanjutkan ke jenjang s — string
  - `deo21`: Sampai sejauh mana/pada tingkat apa Ibu/Bapak akan menyekolahkan [NAMA ANAK SAMP — categorical (1.Tamat SD, 2.SMP sderajat, 3.SMA sederajat, 4.Perguruan tinggi, 5.Terserah anak, 6.Setinggi-tingginya)

#### d_eo01.dta
- **Description**: Survey Data: Module D, Section EO part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `deo01type`: Pihak-pihak yang bertanggung jawab pada pendidikan — string
  - `deo01`: Menurut Ibu/Bapak, apakah [...] bertanggung jawab untuk mendidik [NAMA ANAK SAMP — categorical (1.Ya, 3.Tidak, 8.Tidak tahu, 9.Missing)
  - `deo02`: Apa tanggung jawab terbesar [ — categorical (1.Pendidikan moral dan perilaku, 2.Hal-hal praktis sehari-hari, 3.Pengetahuan umum, 4.Pendidikan agama, 5.Lainnya, 8.Tidak tahu, 9.Missing)
  - `deo02oth`: Apa tanggung jawab terbesar [ — string
  - `deo01tyoth`: Pihak-pihak lain yang bertanggung jawab pada pendidikan — string

#### d_eo03.dta
- **Description**: Survey Data: Module D, Section EO part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `deo03type`: Hal-hal yang diukur terhadap hasil pendidikan — string
  - `deo03`: Bagaimana tingkat kepuasan Ibu/Bapak terhadap [....] ? — categorical (1, 2, 3, 4, 5, 6, 7, 97.Menolak menjawab, 98.Missing)
  - `deo03tyoth`: Hal-hal lain yang diukur terhadap hasil pendidikan — string

#### d_eo07.dta
- **Description**: Survey Data: Module D, Section EO part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `deo07type`: Pihak-pihak yang diajak diskusi dengan kepala sekolah — string
  - `deo07`: Selama tahun ajaran 2015/2016, apakah Ibu/Bapak pernah melakukan diskusi mengena — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `deo08`: Berapa kali Ibu/Bapak melakukan diskusi mengenai [...] dengan Kepala Sekolah [NA — numeric
  - `deo09`: Dalam rangka apa Ibu/Bapak melakukan diskusi mengenai [ — string
  - `deo09oth`: Dalam rangka apa Ibu/Bapak melakukan diskusi mengenai [ — string
  - `deo07tyoth`: Pihak-pihak lain yang diajak diskusi dengan kepala sekolah — string

#### d_eo10.dta
- **Description**: Survey Data: Module D, Section EO part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `deo10type`: Pihak-pihak yang diajak diskusi dengan wali kelas — string
  - `deo10`: Apakah Ibu/Bapak pernah melakukan diskusi mengenai [...] dengan Wali Kelas [NAMA — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `deo11`: Berapa kali Ibu/Bapak melakukan diskusi mengenai [...] dengan Wali Kelas [NAMA A — numeric
  - `deo12`: Dalam rangka apa Ibu/Bapak melakukan diskusi mengenai [ — string
  - `deo12oth`: Dalam rangka apa Ibu/Bapak melakukan diskusi mengenai [ — string
  - `deo10tyoth`: Pihak-pihak lain yang diajak diskusi dengan wali kelas — string

#### d_eo13.dta
- **Description**: Survey Data: Module D, Section EO part 5
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `deo13type`: Pihak-pihak yang diajak diskusi dengan guru lain di sekolah — string
  - `deo13`: Apakah Ibu/Bapak pernah melakukan diskusi mengenai [...] dengan Guru Lain di sek — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `deo14`: Berapa kali Ibu/Bapak melakukan diskusi mengenai [...] dengan Guru Lain di sekol — numeric
  - `deo15`: Dalam rangka apa Ibu/Bapak melakukan diskusi mengenai [ — string
  - `deo15oth`: Dalam rangka apa Ibu/Bapak melakukan diskusi mengenai [ — string
  - `deo13tyoth`: Pihak-pihak lain yang diajak diskusi dengan guru lain di sekolah — string

#### d_hr.dta
- **Description**: Survey Data: Module D, Section HR
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dhr01type`: JENIS HARTA/ASET — string
  - `dhr01`: Apakah rumah tangga ini memiliki [...] saat ini? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu, 9.Missing)
  - `dhr02`: Berapa [...] yang dimiliki RT ini? — numeric
  - `dhr01tyoth`: JENIS HARTA/ASET Lainnya — string

#### d_ir1.dta
- **Description**: Survey Data: Module D, Section IR part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dir01type`: Status responden — numeric
  - `dir02`: Apakah [ — categorical (1.Tidak,Masih hidup,rumah beda, 2.Tidak,Masih hidup di luar desa, 3.Tidak sudah meninggal, 4.Ya Tinggal dirumah ini, 8.Tidak tahu, 9.Missing)
  - `dir03`: Usia [ — numeric
  - `dir04`: Pendidikan yang tertinggi yang pernah/sedang diikuti [ — categorical (0.Tidak sekolah, 1.SD/MI, 2.SMP/MTS, 3.SMA/SMK/MA, 4.Diploma I/II/III, 5.Diploma IV/S1, 6.S2/S3, 95.Lainnya, 98.Tidak tahu, 99.Missing)
  - `dir04oth`: Pendidikan yang tertinggi yang pernah/sedang diikuti [ — string
  - `dir05`: Tingkat/kelas yang ditamatkan [ — categorical (1.Kelas 1, 2.Kelas 2, 3.Kelas 3, 4.Kelas 4, 5.Kelas 5, 6.Kelas 6, 7.Kelas 7, 8.Kelas 8, 9.Kelas 9, 10.Kelas 10, 11.Kelas 11, 12.Kelas 12, 13. D1/D2/D3, 14.D4/S1, 15.S2/S3, 96.Tidak berlaku, 98.Tidak tahu, 99.Missing)
  - `dir06`: Kemampuan baca-tulis [ — categorical (1.Membaca huruf latin, 2.Membaca huruf lain, 3.Membaca huruf latin dan huruf lain, 4.Membaca dan Menulis huruf latin, 5.Membaca dan Menulis huruf lain, 6.Membaca dan Menulis huruf latin dan huruf lain, 7.Tidak bisa baca dan tulis, 98.Tidak tahu, 99.Missing)
  - `dir07`: Status pekerjaan [ — categorical (1.Bekerja, 3.Tidak bekerja, 8.Tidak tahu, 9.Missing)
  - `dir08`: Apa jenis pekerjaan utama [ — categorical (1.Pertanian tanaman padi dan palawija, 2.Hortikultura, 3.Perkebunan, 4.Perikanan, 5.Peternakan, 6.Kehutanan & pertanian lainnya, 7.Pertambangan & penggalian, 8.Industri pengolahan, 9.Listrik & gas, 10.Konstruksi/ bangunan, 11.Perdagangan, 12.Hotel dan rumah makan, 13.Transportasi dan pergudangan, 14.Informasi dan komunikasi, 15.Keuangan dan asuransi, 16.Jasa pendidikan, 17.Jasa kesehatan, 18.Jasa kemasyarakatan, 95.Lainnya, (sebutkan), 98.Tidak tahu)
  - `dir08oth`: Apa jenis pekerjaan utama [ — string
  - `dir09`: Apa status/kedudukan dalam pekerjaan utama [ — categorical (1.Berusaha sendiri, 2.Berusaha dibantu buruh tidak tetap/buruh tidak dibayar, 3.Berusaha dibantu buruh tetap/buruh dibayar, 4.Buruh/ karyawan/ pegawai, 5.Pekerja bebas, 6.Pekerja keluarga atau tidak dibayar, 96.PNS/TNI/POLRI, 98.Tidak tahu)

#### d_ir15.dta
- **Description**: Survey Data: Module D, Section IR part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dir15type`: Tingkat pendidikan — string
  - `dir15`: Dari seluruh anggota rumah tangga Ibu/Bapak tersebut, berapa orang yang masih du — numeric

#### d_ir16.dta
- **Description**: Survey Data: Module D, Section IR part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dir16type`: Hubungan dalam rumah tangga — string
  - `dir16`: Di mana tempat lahir [ — numeric
  - `dir165`: Di mana tempat lahir [ — string
  - `dir166`: Di mana tempat lahir [ — string
  - `dir17x`: Sejak kapan [ — categorical (1.Rp_________, 6.Tidak berlaku, 8.Tidak tahu)
  - `dir17mth`: Sejak kapan [ — numeric
  - `dir17yr`: Sejak kapan [ — numeric

#### d_ir2.dta
- **Description**: Survey Data: Module D, Section IR part 4
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dir10`: Dengan siapa saja [NAMA ANAK SAMPEL] tinggal pada saat ini? — string
  - `dir10k`: Dengan siapa saja [NAMA ANAK SAMPEL] tinggal pada saat ini?#Keluarga lainnya — string
  - `dir10v`: Dengan siapa saja [NAMA ANAK SAMPEL] tinggal pada saat ini?#Lainnya — string
  - `dir11`: APAKAH [NAMA ANAK SAMPEL] TINGGAL BERSAMA WALI MURID (IR10 DILINGKARI JAWABAN — categorical (1.Ya, 3.Tidak)
  - `dir12`: Hubungan wali murid dengan [NAMA ANAK SAMPEL]? — categorical (1.Nenek, 2.Kakek, 3.Paman, 4.Bibi, 5.Saudara laki-laki, 6.Saudara perempuan, 7.Keluarga lainnya, 95.Lainnya)
  - `dir12oth`: Hubungan wali murid dengan [NAMA ANAK SAMPEL]? #Others — string
  - `dir13`: Berapa jumlah total seluruh anggota rumah tangga Ibu/Bapak? — numeric
  - `dir18`: Apakah Agama yang Ibu/Bapak anut? — categorical (1.Islam, 2.Protestan, 3.Katolik, 4.Budha, 5.Hindu, 95.Lainnya)
  - `dir18oth`: Apakah Agama yang Ibu/Bapak anut?#others — string
  - `dir19`: Apa bahasa utama yang digunakan untuk berkomunikasi dengan [NAMA ANAK SAMPEL] se — categorical (1.Indonesia, 2.Melayu, 3.Jawa, 4.Dayak, 5.Madura, 6.Manggarai, 09.Makassar, 95.Lainnya)
  - `dir19oth`: Apa bahasa utama yang digunakan untuk berkomunikasi dengan [NAMA ANAK SAMPEL] se — string
  - `dir20`: Apakah bahasa lain (non-utama) yang digunakan untuk berkomunikasi dengan [NAMA A — string
  - `dir20oth`: Apakah bahasa lain (non-utama) yang digunakan untuk berkomunikasi dengan [NAMA A — string

#### d_ir3.dta
- **Description**: Survey Data: Module D, Section IR part 5
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dir14type`: Tipe keluarga — string
  - `dir14`: Dari seluruh anggota rumah tangga Ibu/Bapak tersebut, berapa orang [ — numeric

#### d_kt.dta
- **Description**: Survey Data: Module D, Section KT
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dkt01`: Apa jenis materi/bahan bangunan yang paling banyak digunakan untuk atap rumah ta — categorical (1.Beton, 2.Genteng, 3.Sirap, 4.Seng, 5.Asbes, 6.Ijuk/rumbia/alang-alang, 7.Bambu/kayu, 95.Lainnya)
  - `dkt01oth`: Apa jenis materi/bahan bangunan yang paling banyak digunakan untuk atap rumah ta — string
  - `dkt02`: Apa jenis materi/bahan bangunan yang paling banyak digunakan untuk dinding rumah — categorical (1.Tembok berplester, 2.Tembok tanpa plester, 3.Kayu berkualitas tinggi, 4.Kayu berkualitas rendah, 5.Bambu/rumbia, 6.Seng, 95.Lainnya)
  - `dkt02oth`: Apa jenis materi/bahan bangunan yang paling banyak digunakan untuk dinding rumah — string
  - `dkt03`: Apa jenis materi/bahan bangunan yang paling banyak digunakan untuk lantai rumah — categorical (1.Marmer/keramik/teraso, 2.Ubin/tegel, 3.Plester/semen bata, 4.Kayu berkualitas tinggi, 5.Kayu berkualitas rendah, 6.Bambu/rumbia, 7.Tanah, 95.Lainnya)
  - `dkt03oth`: Apa jenis materi/bahan bangunan yang paling banyak digunakan untuk lantai rumah — string
  - `dkt04`: Dari manakah sumber air utama untuk minum yang digunakan oleh rumah tangga ini? — categorical (1.Air ledeng (PAM), 2.Sumur pompa, 3.Sumur, 4.Air hujan, 5.Danau, 6.Sumber mata air, 7.Air sungai/kali, 8.Air mineral/aqua, 95.Lainnya)
  - `dkt04oth`: Dari manakah sumber air utama untuk minum yang digunakan oleh rumah tangga ini?# — string
  - `dkt05`: Dimana tempat buang air besar yang paling sering digunakan oleh rumah tangga ini — categorical (1.Jamban sendiri, 2.Jamban bersama, 3.Jamban umum, 6.Tidak punya jamban)
  - `dkt06`: Apa jenis jamban/kloset yang digunakan oleh rumah tangga ini? — categorical (1.Leher angsa, 2.Plengsengan, 3.Cemplung/cubluk)
  - `dkt07`: Kemana tempat pembuangan akhir tinja dari rumah tangga ini? — categorical (1.Septik tank/SPAL, 2.Lubang tanah tertutup, 3.Lubang tanah terbuka, 4.Kolam/sawah, 5.Sungai/kali/danau/laut, 6.Petani/tanah lapang/kebun, 95.Lainnya)
  - `dkt07oth`: Kemana tempat pembuangan akhir tinja dari rumah tangga ini?#others — string
  - `dkt08`: Apakah rumah tangga ini menggunakan listrik? — categorical (1.Ya, 3.Tidak)
  - `dkt09`: Darimana sumber penerangan listrik rumah tangga ini? — categorical (1.Listrik PLN, 3.Listrik non PLN)
  - `dkt10`: Apa jenis bahan bakar utama untuk memasak sehari-hari di rumah tangga ini? — categorical (1.Kayu/arang, 2.Minyak tanah, 3.Gas/listrik)
  - `dkt10oth`: Apa jenis bahan bakar utama untuk memasak sehari-hari di rumah tangga ini?#other — string
  - `dkt11`: Apa jenis bahan bakar lainnya yang digunakan untuk memasak sehari-hari di rumah — string
  - `dkt11oth`: Apa jenis bahan bakar lainnya yang digunakan untuk memasak sehari-hari di rumah — string

#### d_ku.dta
- **Description**: Survey Data: Module D, Section KU
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dku1hpxa`: Telepon/HP informan 1#option — categorical (1.Ada, 6.Tidak ada, 8.Tidak tahu, 9.Missing)
  - `dku1hpxb`: Telepon/HP informan 2#option — categorical (1.Ada, 6.Tidak ada, 8.Tidak tahu, 9.Missing)
  - `dku2`: Apakah I/B bermaksud untuk pindah dalam waktu dekat  (kira-kira 12 bulan ke depa — numeric
  - `dku3ax`: Seandainya pindah, kemana tujuan I/B dan rumah tangga?#Desa#option — categorical (1.Nama, 3.Sama dengan lokasi sekarang, 8.Tidak tahu)
  - `dku3bx`: Seandainya pindah, kemana tujuan I/B dan rumah tangga?#Kecamatan#option — categorical (1.Nama, 3.Sama dengan lokasi sekarang, 8.Tidak tahu)
  - `dku3cx`: Seandainya pindah, kemana tujuan I/B dan rumah tangga?#Kabupaten#option — categorical (1.Nama, 3.Sama dengan lokasi sekarang, 8.Tidak tahu)
  - `dku3dx`: Seandainya pindah, kemana tujuan I/B dan rumah tangga?#Provinsi#option — categorical (1.Nama, 3.Sama dengan lokasi sekarang, 8.Tidak tahu)
  - `dku3d1`: Seandainya pindah, kemana tujuan I/B dan rumah tangga?#Provinsi — string
  - `dku3ex`: Seandainya pindah, kemana tujuan I/B dan rumah tangga?#Negara#option — categorical (1.Nama, 3.Sama dengan lokasi sekarang, 8.Tidak tahu)
  - `dku3e1`: Seandainya pindah, kemana tujuan I/B dan rumah tangga?#Negara — string

#### d_lk.dta
- **Description**: Survey Data: Module D, Section LK
- **Cases**: 235
- **Variables**: 8
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dlk01cd`: Code Propinsi — numeric
  - `dlk02cd`: Code Kabupaten/Kota — numeric
  - `dlk03cd`: Code Kecamatan — numeric
  - `dlk04cd`: Code Kel/Desa — numeric
  - `dlk09x`: Telepon — categorical (6. Tidak ada, 9. Missing)
  - `dlk10x`: hp — categorical (1. Handphone, 6. Tidak ada, 9. Missing)
  - `dlk11`: PEWAWANCARA PERIKSA ALAMAT TEMPAT TINGGAL RESPONDEN — categorical (1.Berada di desa yang sama, 3.Berada di desa yang berbeda)

#### d_ms.dta
- **Description**: Survey Data: Module D, Section MS
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dms01`: Apakah I/B percaya bahwa keputusan/kebijakan pemerintah selalu bertujuan untuk k — categorical (1.Sangat percaya, 2.Percaya, 3.Kurang percaya, 4.Tidak percaya/sangat tidak percaya, 6.Tidak peduli, 8.Tidak tahu)
  - `dms02`: Apakah I/B percaya untuk menitipkan anak (usia 0-12 tahun) kepada tetangga jika — categorical (1.Sangat percaya, 2.Percaya, 3.Kurang percaya, 4.Tidak percaya/sangat tidak percaya, 8.Tidak tahu)
  - `dms03`: Apakah I/B percaya untuk menitipkan rumah pada tetangga jika harus bepergian/men — categorical (1.Sangat percaya, 2.Percaya, 3.Kurang percaya, 4.Tidak percaya/sangat tidak percaya, 6.Tidak peduli, 8.Tidak tahu)
  - `dms04a`: Apakah I/B percaya kepada pengelolaan keuangan [...]:Aparat RT/dusun — categorical (1.Sangat percaya, 2.Percaya, 3.Kurang percaya, 4.Tidak percaya/sangat tidak percaya, 6.Tidak peduli, 8.Tidak tahu)
  - `dms04b`: Apakah I/B percaya kepada pengelolaan keuangan [...]:Pengurus kelompok masyaraka — categorical (1.Sangat percaya, 2.Percaya, 3.Kurang percaya, 4.Tidak percaya/sangat tidak percaya, 6.Tidak peduli, 8.Tidak tahu)
  - `dms04c`: Apakah I/B percaya kepada pengelolaan keuangan [...]:Aparat kampung — categorical (1.Sangat percaya, 2.Percaya, 3.Kurang percaya, 4.Tidak percaya/sangat tidak percaya, 6.Tidak peduli, 8.Tidak tahu)
  - `dms05`: Bagaimana perasaan Ibu/Bapak jika bertetangga dengan orang lain dari suku bangsa — categorical (1.Sangat senang, 2.Senang, 3.Biasa saja, 4.Kurang senang, 5.Tidak senang, 7.Menolak menjawab, 8.Tidak tahu)
  - `dms06`: Bagaimana perasaan Ibu/Bapak jika bertetangga dengan orang lain dari agama lain? — categorical (1.Sangat senang, 2.Senang, 3.Biasa saja, 4.Kurang senang, 5.Tidak senang, 7.Menolak menjawab, 8.Tidak tahu)
  - `dms07`: Bagaimana tanggapan Ibu/Bapak jika di desa ini akan didirikan tempat ibadah agam — categorical (1.Sangat senang, 2.Senang, 3.Biasa saja, 4.Kurang senang, 5.Tidak senang, 7.Menolak menjawab, 8.Tidak tahu)
  - `dms08`: apakah mudah memperoleh/mendapat pinjaman uang dari tetangga untuk kebutuhan men — categorical (1.Sangat mudah, 2.Mudah, 3.Biasa saja, 4.Sulit, 5.Sangat sulit, 8.Tidak tahu)
  - `dms09`: Apakah Ibu/Bapak membantu apabila ada rumah tangga lain meminjam uang untuk kebu — categorical (1.Sangat siap membantu, 2.Siap membantu, 3.Terpaksa, 4.Ragu, 5.Tida mau, 8.Tidak tahu)
  - `dms10`: Seberapa sering Ibu/Bapak bersilaturahim dengan anggota sebatas RW/Dusun/Kampung — categorical (1.Sangat sering, 2.Sering, 3.Kadang-kadang, 4.Jarang, 5.Tidak pernah, 8.Tidak tahu)

#### d_pa.dta
- **Description**: Survey Data: Module D, Section PA
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpa01x`: Kapan tanggal, bulan, dan tahun lahir  [NAMA ANAK SAMPEL]? — categorical (1.Ada, 2.Tahu, 8.Tidak tahu)
  - `dpa011dy`: Kapan tanggal, bulan, dan tahun lahir  [NAMA ANAK SAMPEL]?#Tanggal — numeric
  - `dpa011mth`: Kapan tanggal, bulan, dan tahun lahir  [NAMA ANAK SAMPEL]?#Bulan — numeric
  - `dpa011yr`: Kapan tanggal, bulan, dan tahun lahir  [NAMA ANAK SAMPEL]?#Tahun — numeric
  - `dpa012age`: Kapan tanggal, bulan, dan tahun lahir  [NAMA ANAK SAMPEL]?#Usia — numeric
  - `dpa02x`: Anak ke berapa dari berapa bersaudarakah [NAMA ANAK SAMPEL]? #option — categorical (1.Ada, 8.Tidak tahu)
  - `dpa02a`: Anak ke berapa dari berapa bersaudarakah [NAMA ANAK SAMPEL]? #anak ke__ — numeric
  - `dpa02b`: Anak ke berapa dari berapa bersaudarakah [NAMA ANAK SAMPEL]?#dari__ — numeric
  - `dpa03`: Pendidikan Anak Usia Dini (PAUD) apakah yang pernah diikuti oleh  [NAMA ANAK SAM — string
  - `dpa04`: Saat ini, [NAMA ANAK SAMPEL] duduk di kelas berapa? — categorical (1.Kelas 1, 2.Kelas 2, 3.Kelas 3, 4.Kelas 4, 5.Kelas 5)
  - `dpa05x`: Pada kelas berapa [NAMA ANAK SAMPEL] pernah tinggal kelas dan berapa kali mengul — string
  - `dpa05a`: Pada kelas berapa [NAMA ANAK SAMPEL] pernah tinggal kelas dan berapa kali mengul — numeric
  - `dpa05b`: Pada kelas berapa [NAMA ANAK SAMPEL] pernah tinggal kelas dan berapa kali mengul — numeric
  - `dpa05c`: Pada kelas berapa [NAMA ANAK SAMPEL] pernah tinggal kelas dan berapa kali mengul — numeric
  - `dpa05d`: Pada kelas berapa [NAMA ANAK SAMPEL] pernah tinggal kelas dan berapa kali mengul — numeric
  - `dpa05e`: Pada kelas berapa [NAMA ANAK SAMPEL] pernah tinggal kelas dan berapa kali mengul — numeric
  - `dpa06x`: Berapa hari sekolah [NAMA ANAK SAMPEL] melakukan kegiatan belajar mengajar?#opti — categorical (1.Ada, 8.Tidak tahu)
  - `dpa06`: Berapa hari sekolah [NAMA ANAK SAMPEL] melakukan kegiatan belajar mengajar? — categorical (0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0)
  - `dpa07x`: Dalam satu minggu yang lalu, berapa hari [NAMA ANAK SAMPEL] masuk sekolah?#optio — categorical (1.Ada, 8.Tidak tahu)
  - `dpa07`: Dalam satu minggu yang lalu, berapa hari [NAMA ANAK SAMPEL] masuk sekolah? — categorical (0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0)
  - `dpa08x`: Berapa jarak tempuh ke Sekolah Dasar tempat [NAMA ANAK SAMPEL] bersekolah?#optio — categorical (1.Ada, 8.Tidak tahu)
  - `dpa08`: Berapa jarak tempuh ke Sekolah Dasar tempat [NAMA ANAK SAMPEL] bersekolah? — numeric
  - `dpa09`: Transportasi apa yang biasa digunakan [NAMA ANAK SAMPEL] untuk pergi ke sekolah? — string
  - `dpa09oth`: Transportasi apa yang biasa digunakan [NAMA ANAK SAMPEL] untuk pergi ke sekolah? — string
  - `dpa10x`: Berapa waktu tempuh ke sekolah dengan alat transportasi yang biasa digunakan sek — categorical (1.Ada, 8.Tidak tahu)
  - `dpa10hr`: Berapa waktu tempuh ke sekolah dengan alat transportasi yang biasa digunakan sek — numeric
  - `dpa10mnt`: Berapa waktu tempuh ke sekolah dengan alat transportasi yang biasa digunakan sek — numeric
  - `dpa11x`: Berapa biaya untuk pergi ke sekolah dalam satu kali jalan (termasuk biaya bensin — categorical (1.Ada, 8.Tidak tahu, 9.Missing)
  - `dpa11`: Berapa biaya untuk pergi ke sekolah dalam satu kali jalan (termasuk biaya bensin — string
  - `dpa12`: Apa yang menjadi pertimbangan Ibu/Bapak untuk memilih sekolah bagi [NAMA ANAK SA — string
  - `dpa12oth`: Apa yang menjadi pertimbangan Ibu/Bapak untuk memilih sekolah bagi [NAMA ANAK SA — string
  - `dpa13`: Bagaimana pelayanan pendidikan di sekolah tempat [NAMA ANAK SAMPEL] bersekolah p — categorical (1.Sangat baik, 2.Baik, 3.Tidak baik, 4.Sangat tidak baik, 6.TB, 8.Tidak  tahu)
  - `dpa14`: Bagaimana pelayanan pendidikan di sekolah tempat [NAMA ANAK SAMPEL] bersekolah d — categorical (1.Lebih baik, 2.Sama saja, 3.Lebih buruk, 6.TB, 8.Tidak  tahu)

#### d_pk.dta
- **Description**: Survey Data: Module D, Section PK
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpk01`: Kira-kira keadaan Ibu/Bapak sekarang ini berada di jenjang/tingkat ke berapa? — numeric
  - `dpk02`: Pada jenjang/tingkat kesejahteraan ke berapa keadaan kesejahteraan Ibu/Bapak lim — numeric
  - `dpk03`: Menurut Ibu/Bapak pada jenjang/tingkat kesejahteraan ke berapa kira-kira keadaan — numeric
  - `dpk04`: Apakah Ibu/Bapak merasa sangat bahagia, bahagia, tidak bahagia, atau sangat tida — categorical (1.Sangat bahagia, 2.Bahagia, 3.Tidak bahagia, 4.Sangat tidak bahagia, 9.Missing)

#### d_pm.dta
- **Description**: Survey Data: Module D, Section PM
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpm01type`: JENIS KELOMPOK / LEMBAGA / PERKUMPULAN / ORGANISASI / KEGIATAN — string
  - `dpm01`: Apakah ada Anggota Rumah Tangga (ART) yang berpartisipasi dalam [...]? — categorical (1.Ya., 3.Tidak, 9.Missing)
  - `dpm01tyoth`: JENIS KELOMPOK / LEMBAGA / PERKUMPULAN / ORGANISASI / KEGIATAN lainnya — string

#### d_pm0.dta
- **Description**: Survey Data: Module D, Section PM part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpm0`: Jumlah kelompok organisasi yang diikuti — numeric

#### d_pm2.dta
- **Description**: Survey Data: Module D, Section PM part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpm02`: No urut — numeric
  - `dpm03`: TULISKAN NAMA KELOMPOK / LEMBAGA / PERKUMPULAN / ORGANISASI / KEGIATAN — string
  - `dpm04`: kode — categorical (1.Pelayanan sosial, 2.Produksi, 3.Kerja buruh, 4.Manajemen sumber daya alam, 5.Kredit keuangan, 6.Pemerintah, 7.Agama, 8.Adat, 9.Olahraga/kesenian, 10.Massa/politik, 95.Lainnya)
  - `dpm04oth`: Keterangan KODE Lainnya — string
  - `dpm05`: Berapa jumlah ART yang mengikuti kelompok [...]? — numeric
  - `dpm06`: Apakah Ibu/Bapak mengikuti kelompok [...]? — numeric
  - `dpm07`: Berapa kali Ibu/Bapak mengikuti kegiatan kelompok [...] dalam 3 bulan terakhir? — numeric
  - `dpm08a`: Biasanya berapa orang yang hadir pada kegiatan kelompok [...] dalam 3 bulan tera — numeric
  - `dpm08b`: Biasanya berapa perempuan yang hadir pada kegiatan kelompok [...] dalam 3 bulan — numeric
  - `dpm09`: Apakah semua anggota kelompok [...] tinggal di satu wilayah yang sama? — categorical (1.Ya,semua tinggal di satu RT yang sama, 2.Ya,semua tinggal di satu RW/dusun yang sama, 3.Ya,semua tinggal di satu Desa/kelurahan yang sama, 4.Tidak, ada anggota yang tinggal di luar desa, 8.Tidak tahu)
  - `dpm10`: Dimanakah pertemuan kelompok [...] dilaksanakan? — categorical (1.Di RT tempat rumah tangga tempat responden tinggal bersama anak sampel, 2.Di RW/dusun tempat rumah tangga tempat responden tinggal bersama anak sampel, 3.Di desa tempat rumah tanggal tempat responden tinggal bersama anak sampel, 4.Di luar desa tempat rumah tangga tempat responden tinggal bersama anak sampel, 8.Tidak tahu)

#### d_po.dta
- **Description**: Survey Data: Module D, Section PO
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpo01`: Bagi Ibu/Bapak, anak Ibu/Bapak sebaiknya menyelesaikan pendidikan SD — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo02`: Bagi Ibu/Bapak, lebih penting anak Ibu/Bapak melanjutkan pendidikan ke tingkat S — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo03`: Bagi Ibu/Bapak, lebih penting anak Ibu/Bapak melanjutkan pendidikan ke tingkat S — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo04`: Bagi Ibu/Bapak, lebih penting anak Ibu/Bapak melanjutkan pendidikan ke perguruan — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu, 9.Missing)
  - `dpo05`: ANAK akan berhasil menyelesaikan pendidikan setinggi-tingginya hingga tingkat pe — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo06`: Kepala sekolah cukup aktif dalam mencari  masukan, usulan dan pendapat dari oran — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo07`: Guru kelas terbuka terhadap kritik dan saran orang tua tentang proses belajar di — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo08`: Ibu/Bapak sungkan meminta penjelasan atau menyampaikan pendapat ke Kepala Sekola — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo09`: Komite sekolah memperjuangkan kebijakan-kebijakan sekolah yang sesuai kepentinga — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 6.Belum ada komite, 8.Tidak tahu)
  - `dpo10`: Komite sekolah memperjuangkan kebijakan-kebijakan sekolah yang sesuai kepentinga — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 6.Belum ada komite, 8.Tidak tahu)
  - `dpo11`: Pendidikan [NAMA ANAK SAMPEL] di sekolah adalah sepenuhnya wewenang guru dan Kep — categorical (1.Sangat tidak setuju, 2.Tidak setuju, 3.Setuju, 4.Sangat setuju, 8.Tidak tahu)
  - `dpo12`: Menurut Ibu/Bapak, pekerjaan apa yang Ibu/Bapak harapkan akan dilakukan oleh di — categorical (1.Pejabat lembaga legislative / manajer, 2.Manajer, 3.Tenaga professional (guru, dokter, bidan), 4.Teknisi atau asisten tenaga professional, 5.Tenaga usaha jasa dan usaha penjualan, 6.Operator, 7.Pekerja kasar, 8.PNS, 9.TNI atau kepolisian, 10.Fasilitator / staf program lain di desa, 95.Lainnya)
  - `dpo12oth`: Menurut Ibu/Bapak, pekerjaan apa yang Ibu/Bapak harapkan akan dilakukan oleh di — string

#### d_pr.dta
- **Description**: Survey Data: Module D, Section PR
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpr01`: Apakah [NAMA ANAK SAMPEL] belajar di rumah setiap hari? — categorical (1.Ya, 3.Tidak, 6.Tidak pernah belajar)
  - `dpr02`: Apakah Ibu/Bapak pernah membantu [NAMA ANAK SAMPEL] belajar? — categorical (1.Ya, 3.Tidak)
  - `dpr03`: Mengapa Ibu/Bapak tidak mendampingi [NAMA ANAK SAMPEL] saat belajar di rumah? — string
  - `dpr03oth`: Mengapa Ibu/Bapak tidak mendampingi [NAMA ANAK SAMPEL] saat belajar di rumah?#ot — string
  - `dpr08`: Mata pelajaran apa yang tidak dikuasai oleh [NAMA ANAK SAMPEL]? — string
  - `dpr08oth`: Mata pelajaran apa yang tidak dikuasai oleh [NAMA ANAK SAMPEL]?#others — string
  - `dpr09`: Seberapa sering Ibu/Bapak membaca buku pelajaran/buku yang berkaitan dengan pela — categorical (1.Tidak pernah/hampir tidak pernah, 2.Jarang, 3.Kadang-kadang, 4.Sering, 5.Tidak memiliki buku, 96.Tidak dapat membaca)
  - `dpr10`: Apa kira-kira yang menjadi hambatan/kesulitan Ibu/Bapak/Saudara ketika membantu — string
  - `dpr10oth`: Apa kira-kira yang menjadi hambatan/kesulitan Ibu/Bapak/Saudara ketika membantu — string
  - `dpr11`: Apa yang dilakukan untuk mengatasi kesulitan tersebut? — string
  - `dpr11oth`: Apa yang dilakukan untuk mengatasi kesulitan tersebut? #others — string
  - `dpr12x`: Rata-rata, berapa hari biasanya Ibu/Bapak menyuruh untuk belajar dalam satu ming — categorical (1.Ya, 3.Tidak membacakan, 8.Tidak tahu, 9.Missing)
  - `dpr12`: Rata-rata, berapa hari biasanya Ibu/Bapak menyuruh untuk belajar dalam satu ming — numeric
  - `dpr13`: Menurut Ibu/Bapak, seberapa besar keterlibatan Ibu/Bapak/Saudara telah membantu — categorical (1.Tidak membantu, 2.Sedikit membantu, 3.Membantu, 4.Sangat membantu, 9.Missing)
  - `dpr14`: Selain IBS,Dalam seminggu terakhir, siapa yang paling sering mendampingi [NAMA A — categorical (1.Anak IBS lain, 2.Kerabat yang tinggal serumah, 3.Kerabat yang tidak tinggal serumah, 4.Orang bukan kerabat yang tinggal serumah, 5.Orang bukan kerabat yang tidak serumah, 6.Anak belajar sendiri, 96.Tidak ada, 99.Missing)
  - `dpr15x`: Dalam seminggu terakhir, berapa hari [PR14] mendampingi [NAMA ANAK SAMPEL]?#opti — categorical (1.Ya, 8.Tidak tahu)
  - `dpr15`: Dalam seminggu terakhir, berapa hari [PR14] mendampingi [NAMA ANAK SAMPEL]? — numeric
  - `dpr16x`: Rata-rata, berapa jam sehari [PR14] mendampingi [NAMA ANAK SAMPEL]? #option — categorical (1.Ya, 8.Tidak tahu)
  - `dpr16`: Rata-rata, berapa jam sehari [PR14] mendampingi [NAMA ANAK SAMPEL]? — numeric
  - `dpr17`: Apakah Ibu/Bapak menanyakan pada [PR14] atau [NAMA ANAK SAMPEL] tentang perkemba — categorical (1.Ya, 3.Tidak)
  - `dpr18`: Apakah [PR14] dibayar untuk mendampingi [NAMA ANAK SAMPEL]? — categorical (1.Ya, 3.Tidak)
  - `dpr19x`: Berapa rupiah yang dibayar setiap kali [PR14] datang?#option — categorical (1.Ya, 8.Tidak tahu)
  - `dpr19`: Berapa rupiah yang dibayar setiap kali [PR14] datang? — string
  - `dpr10c`: Apa kira-kira yang menjadi hambatan/kesulitan Ibu/Bapak/Saudara ketika membantu — string

#### d_pr2.dta
- **Description**: Survey Data: Module D, Section PR part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dpr04type`: Hubungan dengan anak sample — string
  - `dpr04`: Apakah [...] mendampingi [NAMA ANAK SAMPEL] belajar di rumah? — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `dpr05`: Berapa hari [...] mendampingi [NAMA ANAK SAMPEL] belajar di rumah? — numeric
  - `dpr06`: Berapa jam sehari [...] mendampingi [NAMA ANAK SAMPEL] belajar di rumah? — numeric
  - `dpr07`: Bagaimana bentuk keterlibatan [ — string
  - `dpr07oth`: Bagaimana bentuk keterlibatan [ — string

#### d_ps.dta
- **Description**: Survey Data: Module D, Section PS
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dps01type`: JENIS PENGELUARAN — string
  - `dps01x`: Berapa besar biaya sekolah [NAMA ANAK SAMPEL] yang dikeluarkan untuk [ — categorical (1.Ya, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `dps01`: Berapa besar biaya sekolah [NAMA ANAK SAMPEL] yang dikeluarkan untuk [ — string
  - `dps02`: Frekuensi membayar — categorical (1.Per hari, 2.Per Minggu, 3.Per Bulan, 4.Per semester, 5.Per tahun, 6.Tidak berlaku, 8.Tidak tahu)
  - `dps01tyoth`: JENIS PENGELUARAN lainnya — string

#### d_tka.dta
- **Description**: Survey Data: Module D, Section TKA
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `dea`: Village ID — string
  - `dscid`: ID SEKOLAH — string
  - `dchildid`: ID ANAK — string
  - `dtka01`: Selama satu bulan terakhir, pernahkah [NAMA ANAK SAMPEL] bekerja untuk mendapatk — categorical (1.Ya, 3.Tidak)
  - `dtka02x`: Berapa minggu [NAMA ANAK SAMPEL] bekerja untuk mendapatkan upah?#option — categorical (1.Tahu, 8.Tidak tahu)
  - `dtka02`: Berapa minggu [NAMA ANAK SAMPEL] bekerja untuk mendapatkan upah? — numeric
  - `dtka03x`: Berapa jam rata-rata per minggu [NAMA ANAK SAMPEL] bekerja untuk mendapatkan upa — categorical (1.Ada, 8.Tidak tahu)
  - `dtka03`: Berapa jam rata-rata per minggu [NAMA ANAK SAMPEL] bekerja untuk mendapatkan upa — numeric
  - `dtka04x`: Selama satu bulan terakhir, kira-kira berapa gaji/upah [NAMA ANAK SAMPEL] dari b — categorical (1.Ada, 8.Tidak tahu)
  - `dtka04`: Selama satu bulan terakhir, kira-kira berapa gaji/upah [NAMA ANAK SAMPEL] dari b — string
  - `dtka05x`: Selama satu minggu terakhir, berapa jam [NAMA ANAK SAMPEL] bekerja untuk mendapa — categorical (1.Tahu, 3.Tidak bekerja selama satu minggu, 8.Tidak tahu)
  - `dtka05hr`: Selama satu minggu terakhir, berapa jam [NAMA ANAK SAMPEL] bekerja untuk mendapa — numeric
  - `dtka05mnt`: Selama satu minggu terakhir, berapa jam [NAMA ANAK SAMPEL] bekerja untuk mendapa — numeric
  - `dtka06x`: Berapa jarak tempuh dari tempat tinggal [NAMA ANAK SAMPEL] ke tempat [NAMA ANAK — categorical (1.Tahu, 8.Tidak tahu)
  - `dtka06`: Berapa jarak tempuh dari tempat tinggal [NAMA ANAK SAMPEL] ke tempat [NAMA ANAK — numeric
  - `dtka07x`: Waktu tempuh bekerja untuk mendapatkan upah sekali jalan dengan alat transportas — categorical (1.Tahu, 8.Tidak tahu)
  - `dtka07hr`: Waktu tempuh bekerja untuk mendapatkan upah sekali jalan dengan alat transportas — numeric
  - `dtka07mnt`: Waktu tempuh bekerja untuk mendapatkan upah sekali jalan dengan alat transportas — numeric
  - `dtka08x`: Pada umur berapa [NAMA ANAK SAMPEL] mulai bekerja untuk mendapatkan upah?#option — categorical (1.Ada, 8.Tidak tahu)
  - `dtka08`: Pada umur berapa [NAMA ANAK SAMPEL] mulai bekerja untuk mendapatkan upah? — numeric
  - `dtka09`: Pernahkah [NAMA ANAK SAMPEL] bekerja untuk membantu usaha keluarga tanpa dibayar — categorical (1.Ya, 3.Tidak)
  - `dtka10x`: Kira-kira berapa hari [NAMA ANAK SAMPEL] bekerja untuk membantu usaha keluarga t — categorical (1.Ada)
  - `dtka10`: Kira-kira berapa hari [NAMA ANAK SAMPEL] bekerja untuk membantu usaha keluarga t — numeric
  - `dtka11x`: Berapa jam rata-rata per minggu [NAMA ANAK SAMPEL] bekerja untuk membantu usaha — categorical (1.Ada, 8.Tidak tahu)
  - `dtka11`: Berapa jam rata-rata per minggu [NAMA ANAK SAMPEL] bekerja untuk membantu usaha — numeric
  - `dtka12x`: Berapa jam [NAMA ANAK SAMPEL] bekerja untuk membantu usaha keluarga tanpa dibaya — categorical (1.Tahu, 3.Tidak bekerja selama satu minggu terakhir, 8.Tidak tahu, 9.Missing)
  - `dtka12hr`: Berapa jam [NAMA ANAK SAMPEL] bekerja untuk membantu usaha keluarga tanpa dibaya — numeric
  - `dtka12mnt`: Berapa jam [NAMA ANAK SAMPEL] bekerja untuk membantu usaha keluarga tanpa dibaya — numeric
  - `dtka13x`: Berapa jarak tempuh  bekerja untuk membantu usaha keluarga tanpa dibayar?#option — categorical (1.Tahu, 8.Tidak tahu)
  - `dtka13`: Berapa jarak tempuh  bekerja untuk membantu usaha keluarga tanpa dibayar? — numeric
  - `dtka14x`: Berapa waktu tempuh bekerja untuk membantu usaha keluarga tanpa dibayar sekali j — categorical (1.Tahu, 8.Tidak tahu)
  - `dtka14hr`: Berapa waktu tempuh bekerja untuk membantu usaha keluarga tanpa dibayar sekali j — numeric
  - `dtka14mnt`: Berapa waktu tempuh bekerja untuk membantu usaha keluarga tanpa dibayar sekali j — numeric
  - `dtka15x`: Sejak umur berapa [NAMA ANAK SAMPEL] mulai bekerja untuk membantu usaha keluarga — categorical (1.Ada, 9.Missing)
  - `dtka15`: Sejak umur berapa [NAMA ANAK SAMPEL] mulai bekerja untuk membantu usaha keluarga — numeric
  - `dtka16`: Apakah [NAMA ANAK SAMPEL] biasa membantu pekerjaan di rumah seperti membersihkan — categorical (1.Ya, 3.Tidak)
  - `dtka17x`: Berapa jam per minggu biasanya [NAMA ANAK SAMPEL] membantu pekerjaan di rumah te — categorical (1.Ada, 8.Tidak tahu)
  - `dtka17`: Berapa jam per minggu biasanya [NAMA ANAK SAMPEL] membantu pekerjaan di rumah te — numeric


### Module E: [Module E Description]

#### e_bo.dta
- **Description**: Survey Data: Module E, Section BO
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `REC_TYPE`:  — string
  - `ebo01`: Apakah Ibu/Bapak mengetahui program Bantuan Oprasional untuk Sekolah yang melipu — categorical (1.Ya, 3.Tidak)
  - `ebo02`: Darimana Ibu/Bapak memperoleh informasi tersebut? — string
  - `ebo02oth`: Darimana Ibu/Bapak memperoleh informasi tersebut?#others — string
  - `ebo03`: Apakah menurut Ibu/Bapak informasi mengenai BOS/BOP/BOSDA yang diterima sudah me — categorical (1.Cukup, 3.Memerlukan tambahan informasi)
  - `ebo04`: Apakah pada Tahun Ajaran 2015/2016 sekolah ini menerima dana dari program BOS/BO — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ebo05`: Apakah Ibu/Bapak tahu besarnya  dana BOS/BOP/BOSDA yang diterima oleh pihak seko — categorical (1.Ya, 3.Tidak)
  - `ebo06x`: Berapa besar dana BOS/BOP/BOSDA yang diterima oleh sekolah ini pada Tahun Ajaran — categorical (1.Rp._____, 8.Tidak tahu)
  - `ebo06`: Berapa besar dana BOS/BOP/BOSDA yang diterima oleh sekolah ini pada Tahun Ajaran — string
  - `ebo07`: Apakah Ibu/Bapak mengetahui siapa saja yang dilibatkan dalam pengelolaan dana pr — categorical (1.Ya, 3.Tidak)
  - `ebo08`: Siapa saja yang terlibat dalam pengelolaan dana program BOS/BOP/BOSDA? — string
  - `ebo08oth`: Siapa saja yang terlibat dalam pengelolaan dana program BOS/BOP/BOSDA?#others — string
  - `ebo09`: APAKAH ADA JAWABAN “B” PADA PERTANYAAN [BO08] — categorical (1.Ya, 3.Tidak)
  - `ebo10`: Dalam hal apa saja komite sekolah terlibat? — string
  - `ebo10oth`: Dalam hal apa saja komite sekolah terlibat?#others — string
  - `ebo11`: Apakah pihak sekolah melaporkan penggunaan dana BOS/BOP/BOSDA kepada Komite Seko — categorical (1.Ya, 3.Tidak)
  - `ebo12`: Apakah anda melihat adanya laporan penggunaan dana BOS/BOP/BOSDA yang dipasang d — categorical (1.Ya, 3.Tidak)

#### e_bo_1_.dta
- **Description**: Survey Data: Module E, Section BO (Alternative)
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ebo01`: Apakah Ibu/Bapak mengetahui program Bantuan Oprasional untuk Sekolah yang melipu — categorical (1.Ya, 3.Tidak)
  - `ebo02`: Darimana Ibu/Bapak memperoleh informasi tersebut? — string
  - `ebo02oth`: Darimana Ibu/Bapak memperoleh informasi tersebut?#others — string
  - `ebo03`: Apakah menurut Ibu/Bapak informasi mengenai BOS/BOP/BOSDA yang diterima sudah me — categorical (1.Cukup, 3.Memerlukan tambahan informasi)
  - `ebo04`: Apakah pada Tahun Ajaran 2015/2016 sekolah ini menerima dana dari program BOS/BO — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ebo05`: Apakah Ibu/Bapak tahu besarnya  dana BOS/BOP/BOSDA yang diterima oleh pihak seko — categorical (1.Ya, 3.Tidak)
  - `ebo06x`: Berapa besar dana BOS/BOP/BOSDA yang diterima oleh sekolah ini pada Tahun Ajaran — categorical (1.Rp._____, 8.Tidak tahu)
  - `ebo06`: Berapa besar dana BOS/BOP/BOSDA yang diterima oleh sekolah ini pada Tahun Ajaran — string
  - `ebo07`: Apakah Ibu/Bapak mengetahui siapa saja yang dilibatkan dalam pengelolaan dana pr — categorical (1.Ya, 3.Tidak)
  - `ebo08`: Siapa saja yang terlibat dalam pengelolaan dana program BOS/BOP/BOSDA? — string
  - `ebo08oth`: Siapa saja yang terlibat dalam pengelolaan dana program BOS/BOP/BOSDA?#others — string
  - `ebo09`: APAKAH ADA JAWABAN — categorical (1.Ya, 3.Tidak)
  - `ebo10`: Dalam hal apa saja komite sekolah terlibat? — string
  - `ebo10oth`: Dalam hal apa saja komite sekolah terlibat?#others — string
  - `ebo11`: Apakah pihak sekolah melaporkan penggunaan dana BOS/BOP/BOSDA kepada Komite Seko — categorical (1.Ya, 3.Tidak)
  - `ebo12`: Apakah anda melihat adanya laporan penggunaan dana BOS/BOP/BOSDA yang dipasang d — categorical (1.Ya, 3.Tidak)

#### e_cov.dta
- **Description**: Survey Data: Module E, Section Cover
- **Cases**: 235
- **Variables**: 40
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `REC_TYPE`:  — string
  - `ecov01b`: JENIS KELAMIN — categorical (1.Laki-laki, 3.Perempuan)
  - `ecov02a1`: Code Pewawancara — string
  - `ecov02b1`: Code Editor — string
  - `ecov02c1`: Code Supervisor — string
  - `etk`: Total Kunjungan — numeric
  - `ecov03a_1`: Tanggal Kunjungan 1 — numeric
  - `ecov03b_1`: Bulan Kunjungan 1 — numeric
  - `ecov03c_1`: Tahun Kunjungan 1 — numeric
  - `ecov04a_1`: Jam mulai kunjungan 1 — numeric
  - `ecov04b_1`: Menit mulai kunjungan 1 — numeric
  - `ecov04c_1`: Jam selesai kunjungan 1 — numeric
  - `ecov04d_1`: Menit selesai kunjungan 1 — numeric
  - `ecov05_1`: Hasil kunjungan 1 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ecov06_1`: Alasan untuk COV05=3 kunjungan 1 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `ecov03a_2`: Tanggal Kunjungan 2 — numeric
  - `ecov03b_2`: Bulan Kunjungan 2 — numeric
  - `ecov03c_2`: Tahun Kunjungan 2 — numeric
  - `ecov04a_2`: Jam mulai kunjungan 2 — numeric
  - `ecov04b_2`: Menit mulai kunjungan 2 — numeric
  - `ecov04c_2`: Jam selesai kunjungan 2 — numeric
  - `ecov04d_2`: Menit selesai kunjungan 2 — numeric
  - `ecov05_2`: Hasil kunjungan 2 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ecov06_2`: Alasan untuk COV05=3 kunjungan 2 — categorical (1. Tidak ada di tempat / Tidak ditemukan)
  - `ecov03a_3`: Tanggal Kunjungan 3 — numeric
  - `ecov03b_3`: Bulan Kunjungan 3 — numeric
  - `ecov03c_3`: Tahun Kunjungan 3 — numeric
  - `ecov04a_3`: Jam mulai kunjungan 3 — numeric
  - `ecov04b_3`: Menit mulai kunjungan 3 — numeric
  - `ecov04c_3`: Jam selesai kunjungan 3 — numeric
  - `ecov04d_3`: Menit selesai kunjungan 3 — numeric
  - `ecov05_3`: Hasil kunjungan 3 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ecov06_3`: Alasan untuk COV05=3 kunjungan 3 — categorical (1. Tidak ada di tempat / Tidak ditemukan)
  - `ecov06c`: Consent respondent — categorical (1.Ya, 3.Tidak)
  - `ecov07a`: Observasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `ecov07b`: Verifikasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `ecov08`: Pemeriksaan oleh Supervisor — categorical (1. Diperiksa tanpa kesalahan, 2. Diperiksa dan dikoreksi, 3. Tidak diperiksa,__)
  - `ecov08_ot`: Lainnya,___ — string
  - `ecov09`: Pemeriksaan oleh Editor — categorical (1. Data dientri, tanpa kesalahan, 2. Data dientri dan dikoreksi)
  - `ecov09_ot`: Lainnya,___ — string

#### e_cov_1_.dta
- **Description**: Survey Data: Module E, Section Cover (Alternative)
- **Cases**: 235
- **Variables**: 40
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ecov01b`: JENIS KELAMIN — categorical (1.Laki-laki, 3.Perempuan)
  - `ecov02a1`: Code Pewawancara — string
  - `ecov02b1`: Code Editor — string
  - `ecov02c1`: Code Supervisor — string
  - `etk`: Total Kunjungan — numeric
  - `ecov03a_1`: Tanggal Kunjungan 1 — numeric
  - `ecov03b_1`: Bulan Kunjungan 1 — numeric
  - `ecov03c_1`: Tahun Kunjungan 1 — numeric
  - `ecov04a_1`: Jam mulai kunjungan 1 — numeric
  - `ecov04b_1`: Menit mulai kunjungan 1 — numeric
  - `ecov04c_1`: Jam selesai kunjungan 1 — numeric
  - `ecov04d_1`: Menit selesai kunjungan 1 — numeric
  - `ecov05_1`: Hasil kunjungan 1 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ecov06_1`: Alasan untuk COV05=3 kunjungan 1 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `ecov03a_2`: Tanggal Kunjungan 2 — numeric
  - `ecov03b_2`: Bulan Kunjungan 2 — numeric
  - `ecov03c_2`: Tahun Kunjungan 2 — numeric
  - `ecov04a_2`: Jam mulai kunjungan 2 — numeric
  - `ecov04b_2`: Menit mulai kunjungan 2 — numeric
  - `ecov04c_2`: Jam selesai kunjungan 2 — numeric
  - `ecov04d_2`: Menit selesai kunjungan 2 — numeric
  - `ecov05_2`: Hasil kunjungan 2 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ecov06_2`: Alasan untuk COV05=3 kunjungan 2 — categorical (1. Tidak ada di tempat / Tidak ditemukan)
  - `ecov03a_3`: Tanggal Kunjungan 3 — numeric
  - `ecov03b_3`: Bulan Kunjungan 3 — numeric
  - `ecov03c_3`: Tahun Kunjungan 3 — numeric
  - `ecov04a_3`: Jam mulai kunjungan 3 — numeric
  - `ecov04b_3`: Menit mulai kunjungan 3 — numeric
  - `ecov04c_3`: Jam selesai kunjungan 3 — numeric
  - `ecov04d_3`: Menit selesai kunjungan 3 — numeric
  - `ecov05_3`: Hasil kunjungan 3 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `ecov06_3`: Alasan untuk COV05=3 kunjungan 3 — categorical (1. Tidak ada di tempat / Tidak ditemukan)
  - `ecov06c`: Consent respondent — categorical (1.Ya, 3.Tidak)
  - `ecov07a`: Observasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `ecov07b`: Verifikasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `ecov08`: Pemeriksaan oleh Supervisor — categorical (1. Diperiksa tanpa kesalahan, 2. Diperiksa dan dikoreksi, 3. Tidak diperiksa,__)
  - `ecov08_ot`: Lainnya,___ — string
  - `ecov09`: Pemeriksaan oleh Editor — categorical (1. Data dientri, tanpa kesalahan, 2. Data dientri dan dikoreksi)
  - `ecov09_ot`: Lainnya,___ — string

#### e_cp.dta
- **Description**: Survey Data: Module E, Section CP part 1
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `REC_TYPE`:  — string
  - `ecp01`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara? — categorical (1.Indonesia)
  - `ecp01oth`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara?#others — string
  - `ecp02`: Bahasa lain apa yang digunakan? — string
  - `ecp02oth`: Bahasa lain apa yang digunakan?#others — string
  - `ecp03`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangs — string
  - `ecp03oth`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangs — string
  - `ecp04`: Bagaimana penilaian enumerator terhadap ketepatan jawaban responden? — categorical (1.Sangat baik, 2.Baik, 3.Tidak baik, 4.Sangat tidak baik)
  - `enote1`: Interview note — string
  - `enote2`: Interview note — string
  - `enote3`: Interview note — string
  - `enote4`: Interview note — string
  - `enote5`: Interview note — string
  - `enote6`: Interview note — string
  - `enote7`: Interview note — string
  - `enote8`: Interview note — string
  - `enote9`: Interview note — string
  - `enote10`: Interview note — string
  - `enote11`: Interview note — string
  - `enote12`: Interview note — string
  - `enote13`: Interview note — string
  - `enote14`: Interview note — string
  - `enote15`: Interview note — string

#### e_cp_1_.dta
- **Description**: Survey Data: Module E, Section CP part 1 (Alternative)
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ecp01`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara? — categorical (1.Indonesia)
  - `ecp01oth`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara?#others — string
  - `ecp02`: Bahasa lain apa yang digunakan? — string
  - `ecp02oth`: Bahasa lain apa yang digunakan?#others — string
  - `ecp03`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangs — string
  - `ecp03oth`: Siapa saja (orang lain selain responden) yang hadir pada saat wawancara berlangs — string
  - `ecp04`: Bagaimana penilaian enumerator terhadap ketepatan jawaban responden? — categorical (1.Sangat baik, 2.Baik, 3.Tidak baik, 4.Sangat tidak baik)
  - `enote1`: Interview note — string
  - `enote2`: Interview note — string
  - `enote3`: Interview note — string
  - `enote4`: Interview note — string
  - `enote5`: Interview note — string
  - `enote6`: Interview note — string
  - `enote7`: Interview note — string
  - `enote8`: Interview note — string
  - `enote9`: Interview note — string
  - `enote10`: Interview note — string
  - `enote11`: Interview note — string
  - `enote12`: Interview note — string
  - `enote13`: Interview note — string
  - `enote14`: Interview note — string
  - `enote15`: Interview note — string

#### e_hd.dta
- **Description**: Survey Data: Module E, Section HD
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `REC_TYPE`:  — string
  - `ehd01`: Apakah Komite Sekolah pernah diundang Dinas Pendidikan Kabupaten/Kota — categorical (1.Ya, 3.Tidak)
  - `ehd02`: Berapa kali? — numeric
  - `ehd06`: Apakah Kepala Sekolah pernah dipanggil oleh Dinas Pendidikan Kabupaten/Kota atau — categorical (1.Ya, 3.Tidak)
  - `ehd07`: Apa alasan pemanggilan tersebut? — string
  - `ehd07oth`: Apa alasan pemanggilan tersebut?#others — string
  - `ehd08a`: Memperhatikan kebutuhan sarana/ prasarana — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd08b`: Memperhatikan kebutuhan sumber daya manusia (SDM) kepala sekolah dan guru, dari — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd08c`: Memberikan otonomi bagi Kepala Sekolah dan para guru untuk menentukan kebijakan — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)

#### e_hd02.dta
- **Description**: Survey Data: Module E, Section HD part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `REC_TYPE`:  — string
  - `ehd03type`: HD03TYPE — string
  - `ehd03x`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd03`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — numeric
  - `ehd04`: Dengan cara apa Komite Sekolah [...]? — string
  - `ehd04oth`: Dengan cara apa Komite Sekolah [...]?#Others — string
  - `ehd05`: Secara keseluruhan, apakah Dinas menanggapi permohonan/ laporan Komite Sekolah t — categorical (1.Ya, memuaskan, 3.Ya, Tidak memuaskan, 6.Tidak memberi tanggapan)

#### e_hd02_1_.dta
- **Description**: Survey Data: Module E, Section HD part 2 (Alternative)
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ehd03type`: HD03TYPE — string
  - `ehd03x`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd03`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — numeric
  - `ehd04`: Dengan cara apa Komite Sekolah [...]? — string
  - `ehd04oth`: Dengan cara apa Komite Sekolah [...]?#Others — string
  - `ehd05`: Secara keseluruhan, apakah Dinas menanggapi permohonan/ laporan Komite Sekolah t — categorical (1.Ya, memuaskan, 3.Ya, Tidak memuaskan, 6.Tidak memberi tanggapan)

#### e_hd2.dta
- **Description**: Survey Data: Module E, Section HD part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ehd03type`: HD03TYPE — string
  - `ehd03x`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd03`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — numeric
  - `ehd04`: Dengan cara apa Komite Sekolah [...]? — string
  - `ehd04oth`: Dengan cara apa Komite Sekolah [...]?#Others — string
  - `ehd05`: Secara keseluruhan, apakah Dinas menanggapi permohonan/ laporan Komite Sekolah t — categorical (1.Ya, memuaskan, 3.Ya, Tidak memuaskan, 6.Tidak memberi tanggapan)

#### e_hd2_1_.dta
- **Description**: Survey Data: Module E, Section HD part 3 (Alternative)
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ehd03type`: HD03TYPE — string
  - `ehd03x`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd03`: Pernahkah Komite sekolah [...] ke Dinas Pendidikan Kabupaten/Kota atau Cabang Di — numeric
  - `ehd04`: Dengan cara apa Komite Sekolah [...]? — string
  - `ehd04oth`: Dengan cara apa Komite Sekolah [...]?#Others — string
  - `ehd05`: Secara keseluruhan, apakah Dinas menanggapi permohonan/ laporan Komite Sekolah t — categorical (1.Ya, memuaskan, 3.Ya, Tidak memuaskan, 6.Tidak memberi tanggapan)

#### e_hd_1_.dta
- **Description**: Survey Data: Module E, Section HD (Alternative)
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ehd01`: Apakah Komite Sekolah pernah diundang Dinas Pendidikan Kabupaten/Kota — categorical (1.Ya, 3.Tidak)
  - `ehd02`: Berapa kali? — numeric
  - `ehd06`: Apakah Kepala Sekolah pernah dipanggil oleh Dinas Pendidikan Kabupaten/Kota atau — categorical (1.Ya, 3.Tidak)
  - `ehd07`: Apa alasan pemanggilan tersebut? — string
  - `ehd07oth`: Apa alasan pemanggilan tersebut?#others — string
  - `ehd08a`: Memperhatikan kebutuhan sarana/ prasarana — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd08b`: Memperhatikan kebutuhan sumber daya manusia (SDM) kepala sekolah dan guru, dari — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehd08c`: Memberikan otonomi bagi Kepala Sekolah dan para guru untuk menentukan kebijakan — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)

#### e_hs.dta
- **Description**: Survey Data: Module E, Section HS
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ehs01a`: Melibatkan Komite Sekolah/ orang tua/ masyarakat dalam perencanaan program sekol — categorical (1.Sangat kecil, 2.Kecil, 3.Besar, 4.Sangat besar, 8.Tidak tahu)
  - `ehs01b`: Melibatkan Komite Sekolah/ orang tua/ masyarakat dalam mengawasi pelaksanaan pro — categorical (1.Sangat kecil, 2.Kecil, 3.Besar, 4.Sangat besar, 8.Tidak tahu)
  - `ehs01c`: Menerima usul, pendapat dan kritik dari Komite/ orang tua/ masyarakat — categorical (1.Sangat kecil, 2.Kecil, 3.Besar, 4.Sangat besar, 8.Tidak tahu)
  - `ehs01d`: Menjelaskan kebijakan-kebijakan sekolah yang  diterapkannya secara terbuka — categorical (1.Sangat kecil, 2.Kecil, 3.Besar, 4.Sangat besar, 8.Tidak tahu)
  - `ehs01e`: Menjelaskan penggunaan dan pengelolaan keuangan sekolah secara terbuka — categorical (1.Sangat kecil, 2.Kecil, 3.Besar, 4.Sangat besar, 8.Tidak tahu)
  - `ehs02`: Apakah Kepala Sekolah mudah diajak bekerja sama? — categorical (1.Sangat tidak mudah, 2.Tidak mudah, 3.Mudah, 4.Sangat mudah, 8.Tidak tahu)

#### e_ik.dta
- **Description**: Survey Data: Module E, Section IK
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `eik01x`: Kapan Komite Sekolah di [NAMA SEKOLAH SAMPEL] ini pertama kali dibentuk?#option — categorical (1.Ya, 8.Tidak tahu)
  - `eik01mth`: Kapan Komite Sekolah di [NAMA SEKOLAH SAMPEL] ini pertama kali dibentuk?#Bulan — numeric
  - `eik01yr`: Kapan Komite Sekolah di [NAMA SEKOLAH SAMPEL] ini pertama kali dibentuk?#Tahun — numeric
  - `eik02`: Apakah Komite Sekolah ini sudah memiliki Anggaran Dasar / Anggaran Rumah Tangga? — categorical (1.Ya, 3.Tidak)
  - `eik03`: Apakah Komite Sekolah ini memiliki masa kepengurusan? — categorical (1.Ya, 3.Tidak)
  - `eik04`: Berapa tahun masa kepengurusan tersebut? — numeric
  - `eik05x`: Kapan kepengurusan Komite Sekolah yang ada sekarang dibentuk?#option — categorical (1.Ya, 8.Tidak tahu)
  - `eik05mth`: Kapan kepengurusan Komite Sekolah yang ada sekarang dibentuk?#Bulan — numeric
  - `eik05yr`: Kapan kepengurusan Komite Sekolah yang ada sekarang dibentuk?#Tahun — numeric
  - `eik06`: Apakah Komite Sekolah ini hanya mengurusi satu sekolah ini saja? — categorical (1.Ya, 3.Tidak)
  - `eik07`: Apakah pengurus/anggota Komite Sekolah mendapatkan gaji (insentif)? — categorical (1.Ya, 3.Tidak)
  - `eik08`: Berapa besarnya gaji/insentif per bulan? — string
  - `eik09`: Dari mana sumber dana gaji/insentif tersebut? — string
  - `eik09oth`: Dari mana sumber dana gaji/insentif tersebut? #others — string
  - `eik10`: Komite Sekolah mendapatkan dana dari pihak sekolah untuk membiayai kegiatan-kegi — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `eik11`: Berapa besarnya dana tersebut? — string
  - `eik12`: Apakah pihak sekolah menyediakan ruangan khusus untuk sekretariat/kantor Komite — categorical (1.Ya, 3.Tidak)

#### e_ir.dta
- **Description**: Survey Data: Module E, Section IR
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: VillageID — string
  - `escid`: SchoolID(sequence) — string
  - `eir01`: Apakah sekolah ini memiliki komite sekolah yang aktif? — categorical (1.      Ya, memiliki komite sekolah dan aktif, 2.      Ya, memiliki komite sekolah namun tidak aktif)
  - `eir02`: Apa tingkat pendidikan tertinggi yang ditamatkan Ibu/Bapak? — categorical (00.     Tidak tamat SD, 01.     Tamat SD, 02.     Tamat SMP, 03.     Tamat SMA, 04.D1/D2/D3, 05.     D4/S1, 08.Paket B, 09.Paket C, 95.Lainnya)
  - `eir02oth`: Apa tingkat pendidikan tertinggi yang ditamatkan Ibu/Bapak?#others — string
  - `eir03`: Apa jabatan Ibu/Bapak di Komite Sekolah? — categorical (1.Ketua, 2.Wakil ketua, 3.Sekretaris, 4.Bendahara, 5.Anggota, 95.Lainnya)
  - `eir03oth`: Apa jabatan Ibu/Bapak di Komite Sekolah?#others — string
  - `eir04mth`: Sejak kapan Ibu/Bapak menjabat #bulan — numeric
  - `eir04yr`: Sejak kapan Ibu/Bapak menjabat #tahun — numeric
  - `eir05`: Apakah sehari-hari Ibu/Bapak tinggal di desa tempat sekolah berada? — categorical (1.Ya, 3.Tidak)
  - `eir06x`: Berapa jarak dari rumah Ibu/Bapak ke sekolah?#option — categorical (1.Tahu)
  - `eir06`: Berapa jarak dari rumah Ibu/Bapak ke sekolah? — numeric
  - `eir07x`: Berapa waktu tempuh dari rumah Ibu/Bapak ke sekolah dengan alat transportasi yan — categorical (1.Tahu)
  - `eir07hr`: Berapa waktu tempuh dari rumah Ibu/Bapak ke sekolah dengan alat transportasi yan — numeric
  - `eir07mnt`: Berapa waktu tempuh dari rumah Ibu/Bapak ke sekolah dengan alat transportasi yan — numeric
  - `eir10`: Apakah Ibu/Bapak juga menjadi anggota/pengurus Komite di sekolah lain? — categorical (1.Ya, 3.Tidak)

#### e_ir08.dta
- **Description**: Survey Data: Module E, Section IR part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: VillageID — string
  - `escid`: SchoolID(sequence) — string
  - `eir08type`: JENIS KELOMPOK / LEMBAGA / PERKUMPULAN / ORGANISASI — string
  - `eir08`: Selain di komite sekolah, apakah saat ini Ibu/Bapak juga secara aktif terlibat a — categorical (1.Ya, 3.Tidak)
  - `eir09`: Apakah [...] berada di desa  tempat sekolah berada? — categorical (1.Ya, 3.Tidak)
  - `eir08tyoth`: JENIS KELOMPOK / LEMBAGA / PERKUMPULAN / ORGANISASI#others — string

#### e_ko.dta
- **Description**: Survey Data: Module E, Section KO
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: VillageID — string
  - `escid`: SchoolID(sequence) — string
  - `eko01`: apakah perkembangan dan/atau pertanggungjawaban realisasi APBS atau realisasi KA — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `eko05`: Apakah surat perintah kerja (SPK) proyek sekolah harus ditandatangani oleh Ketua — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `eko06`: Selama tahun ajaran 2015/2016, apakah pihak sekolah melakukan pembangunan/rehabi — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `eko07`: Apakah Komite Sekolah dilibatkan dalam mengawasi pelaksanaan pembangunan/rehabil — categorical (1.Ya, 3.Tidak)
  - `eko08`: Apakah Komite Sekolah memeriksa laporan keuangan kegiatan pembangunan/rehabilita — categorical (1.Ya, 3.Tidak)
  - `eko09a`: Kepala Sekolah memberikan laporan keuangan akhir tahun ajaran 2015/2016 pada Kom — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `eko09b`: Ibu/Bapak memeriksa laporan keuangan tersebut? — categorical (1.Ya, 3.Tidak)
  - `eko09c`: Anggota Komite Sekolah yang lain memeriksa laporan keuangan tersebut? — categorical (1.Ya, 3.Tidak)
  - `eko09d`: Laporan keuangan tersebut dibahas dalam rapat internal Komite Sekolah? — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku)
  - `eko09e`: Kepala Sekolah pernah memberikan penjelasan tentang laporan keuangan tersebut? — categorical (1.Ya, 3.Tidak)
  - `eko09f`: Komite Sekolah pernah meminta klarifikasi/penjelasan atas laporan keuangan terse — categorical (1.Ya, 3.Tidak)
  - `eko09g`: Jawaban atas permintaan klarifikasi itu memuaskan Komite Sekolah? — categorical (1.Ya, 3.Tidak)
  - `eko10`: Apakah Ibu/Bapak secara rutin memeriksa kondisi sekolah? — categorical (1.Ya, 3.Tidak)
  - `eko11`: Apa saja yang menjadi perhatian Ibu/Bapak dalam memeriksa kondisi sekolah? — string
  - `eko11oth`: Apa saja yang menjadi perhatian Ibu/Bapak dalam memeriksa kondisi sekolah?#other — string
  - `eko12`: Dalam satu bulan terakhir, berapa kali Ibu/Bapak datang ke sekolah untuk memerik — numeric
  - `eko13`: Selama Ibu/Bapak menjabat sebagai Komite Sekolah, apakah perilaku dan kualitas g — categorical (1.Ya, 3.Tidak)
  - `eko14`: Dalam aspek apa sajakah masalah tersebut terjadi? — string
  - `eko14oth`: Dalam aspek apa sajakah masalah tersebut terjadi?#others — string
  - `eko15`: Apakah masalah-masalah tersebut pernah dibahas dalam rapat Komite Sekolah? — categorical (1.Ya, 3.Tidak)
  - `eko16`: Apakah Ibu/Bapak atau anggota Komite Sekolah yang lain pernah secara langsung me — categorical (1.Ya, 3.Tidak)
  - `eko17`: Apakah guru yang bersangkutan kemudian memperbaiki diri setelah ditegur? — categorical (1.Ya seterusnya hingga sekarang, 2.Ya pada awalnya, namun kembali seperti dulu, 3.Tidak, 5.Lainnya)
  - `eko17oth`: Apakah guru yang bersangkutan kemudian memperbaiki diri setelah ditegur?#others — string
  - `eko18`: Apakah masalah guru ini  pernah disampaikan Ibu/Bapak atau anggota Komite Sekola — categorical (1.Ya, 3.Tidak)
  - `eko19`: Apakah Kepala Sekolah mengambil tindakan untuk menanggapi masalah tersebut? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `eko20`: Secara umum, apakah tindakan Kepala Sekolah dalam menyelesaikan masalah itu cuku — categorical (1.Ya, 3.Tidak)

#### e_ko02.dta
- **Description**: Survey Data: Module E, Section KO part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: VillageID — string
  - `escid`: SchoolID(sequence) — string
  - `eko02type`: Cara menyampaikan laporan — string
  - `eko02`: Apakah laporan tersebut disampaikan [...]? — categorical (1.Ya, 3.Tidak)
  - `eko03`: Selama tahun ajaran 2015/2016, berapa kali laporan diberikan/ disampaikan [...]? — numeric
  - `eko04`: Siapa saja yang hadir/menerima laporan [...] ? — string
  - `eko04oth`: Siapa saja yang hadir/menerima laporan [...] ?#others — string

#### e_ko2.dta
- **Description**: Survey Data: Module E, Section KO part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: VillageID — string
  - `escid`: SchoolID(sequence) — string
  - `eko02type`: Cara menyampaikan laporan — string
  - `eko02`: Apakah laporan tersebut disampaikan [...]? — categorical (1.Ya, 3.Tidak)
  - `eko03`: Selama tahun ajaran 2015/2016, berapa kali laporan diberikan/ disampaikan [...]? — numeric
  - `eko04`: Siapa saja yang hadir/menerima laporan [...] ? — string
  - `eko04oth`: Siapa saja yang hadir/menerima laporan [...] ?#others — string

#### e_lk.dta
- **Description**: Survey Data: Module E, Section LK
- **Cases**: 235
- **Variables**: 8
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: VillageID — string
  - `escid`: SchoolID(sequence) — string
  - `elk01cd`: Code Propinsi — numeric
  - `elk02cd`: Code Kabupaten/Kota — numeric
  - `elk03cd`: Code Kecamatan — numeric
  - `elk04cd`: Code Kel/Desa — numeric
  - `elk09x`: Telepon — categorical (6. Tidak ada)
  - `elk10x`: hp — categorical (1. Telepon, 6. Tidak ada)

#### e_pk.dta
- **Description**: Survey Data: Module E, Section PK
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `epk01`: Bagaimana kepengurusan Komite Sekolah periode sekarang ini dibentuk? — categorical (1. Melalui proses pemilihan yang diadakan dalam suatu pertemuan, 2.Ditunjuk oleh Sekolah, 3. Ditunjuk oleh anggota/pengurus sebelumnya, 5.Lainnya)
  - `epk01oth`: Bagaimana kepengurusan Komite Sekolah periode sekarang ini dibentuk?#others — string
  - `epk02`: Apakah proses pemilihan tersebut diawali dengan pembentukan Panitia Persiapan? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `epk03`: Siapa saja yang menjadi anggota Panitia Persiapan? — string
  - `epk03oth`: Siapa saja yang menjadi anggota Panitia Persiapan?#others — string
  - `epk04`: Siapa saja yang hadir dalam pertemuan/rapat pemilihan pengurus Komite Sekolah ya — string
  - `epk04oth`: Siapa saja yang hadir dalam pertemuan/rapat pemilihan pengurus Komite Sekolah ya — string
  - `epk05`: Dalam pertemuan tersebut, dari mana nama-nama para calon pengurus/anggota Komite — categorical (1.Seluruhnya diusulkan oleh Panitia Persiapan, 2.Seluruhnya diusulkan oleh Kepala Sekolah, 3.Seluruhnya diusulkan oleh anggota Komite Sekolah sebelumnya, 4.Seluruhnya hanya diambil dari nama-nama anggota BP3/Komite Sekolah sebelumnya, 5.Seluruhnya diusulkan oleh para peserta rapat secara terbuka, 95.Lainnya)
  - `epk05oth`: Dalam pertemuan tersebut, dari mana nama-nama para calon pengurus/anggota Komite — string
  - `epk06`: Dalam pertemuan tersebut, bagaimana cara menentukan Ketua Komite Sekolah? — categorical (1.Musyawarah-mufakat tanpa pemungutan suara, 2.Melalui pemungutan suara, 3.Ditunjuk oleh Kepala Sekolah)
  - `epk06oth`: Dalam pertemuan tersebut, bagaimana cara menentukan Ketua Komite Sekolah?#others — string
  - `epk07`: Bagaimana cara menentukan pengurus selain Ketua dan Wakil Komite Sekolah? — categorical (1.Musyawarah-mufakat tanpa pemungutan suara, 2.Melalui pemungutan suara, 3.Ditunjuk oleh Kepala Sekolah, 4.Ditunjuk oleh Panitia Persiapan, 5.Ditunjuk oleh ketua komite, 95.Lainnya)
  - `epk07oth`: Bagaimana cara menentukan pengurus selain Ketua dan Wakil Komite Sekolah?#others — string

#### e_pm.dta
- **Description**: Survey Data: Module E, Section PM
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `epm01`: Apakah selama ini pihak sekolah memberi kesempatan kepada orang tua siswa untuk — categorical (1.Ya, 3.Tidak)
  - `epm02`: Dengan cara apa saja orang tua siswa menyampaikan usul, pendapat, keluhan terseb — string
  - `epm02oth`: Dengan cara apa saja orang tua siswa menyampaikan usul, pendapat, keluhan terseb — string
  - `epm03`: PEWAWANCARA PERIKSA:   APAKAH ADA JAWABAN B PADA PM02 ? — categorical (1.Ya, 3.Tidak)
  - `epm04`: Apakah orang tua siswa pernah menyampaikan usul, pendapat, keluhan... — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `epm05`: apakah masyarakat selain orang tua siswa  pernah menyampaikan usul, pendapat.. — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `epm06`: PEWAWANCARA PERIKSA:   APAKAH [PM04] dan/atau [PM05]  =  1 — categorical (1.Ya, 3.Tidak)
  - `epm07`: Apa saja yang pernah Komite Sekolah lakukan untuk menindaklanjuti usul/pendapat/ — string
  - `epm07oth`: Apa saja yang pernah Komite Sekolah lakukan untuk menindaklanjuti usul/pendapat/ — string

#### e_pm08.dta
- **Description**: Survey Data: Module E, Section PM part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `epm08type`: PM08TYPE — string
  - `epm08`: apakah Komite Sekolah pernah mengadakan pertemuan dengan [...] untuk mengatasi m — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu)
  - `epm09`: Secara umum, seberapa efektif pertemuan dengan [...] dapat mengatasi masalah sek — categorical (1.Tidak efektif, 2.Kurang efektif, 3.Efektif, 4.Sangat efektif)

#### e_pm10.dta
- **Description**: Survey Data: Module E, Section PM part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `epm10type`: PM10TYPE — string
  - `epm10`: Selama tahun ajaran 2015/2016, apakah informasi tentang [ — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu)
  - `epm11`: Media apa yang digunakan untuk penyebarluasan informasi [ — string
  - `epm11oth`: Media apa yang digunakan untuk penyebarluasan informasi [ — string

#### e_pr.dta
- **Description**: Survey Data: Module E, Section PR
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `epr04`: PEWAWANCARA PERIKSA: APAKAH PR01 ADA YANG DILINGKARI — categorical (1.Ya, 3.Tidak)
  - `epr05`: Untuk tujuan apa penggalangan sumbangan non uang tersebut? — string
  - `epr05oth`: Untuk tujuan apa penggalangan sumbangan non uang tersebut?#others — string
  - `epr06`: apakah Komite Sekolah telah memberikan hasil dalam pemenuhan kebutuhan sekolah, — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `epr07`: Menurut Ibu/Bapak, hal-hal apa sajakah yang menyebabkan kerja Komite Sekolah bel — string
  - `epr07oth`: Menurut Ibu/Bapak, hal-hal apa sajakah yang menyebabkan kerja Komite Sekolah bel — string

#### e_pr01.dta
- **Description**: Survey Data: Module E, Section PR part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `epr01type`: Pihak non sekolah — string
  - `epr01`: Selama tahun ajaran 2015/2016, apakah Komite Sekolah mengumpulkan sumbangan non- — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `epr02`: Dalam bentuk apakah sumbangan tersebut? — string
  - `epr02oth`: Dalam bentuk apakah sumbangan tersebut?#others — string
  - `epr03`: Menurut Ibu/Bapak, berapa besar sumbangan tersebut? — categorical (1.Sangat kecil, 2.Kecil, 3.Besar, 4.Sangat besar)
  - `epr01tyoth`: Pihal lain di luar sekolah — string

#### e_pu.dta
- **Description**: Survey Data: Module E, Section PU
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `epu01a`: Kondisi fisik fasilitas di sekolah ini — categorical (1.Sangat belum memuaskan, 2.Belum memuaskan, 3.Memuaskan, 4.Sangat memuaskan)
  - `epu01b`: Rata-rata hasil belajar/nilai siswa sepanjang Tahun Ajaran 2015/2016 di sekolah — categorical (1.Sangat belum memuaskan, 2.Belum memuaskan, 3.Memuaskan, 4.Sangat memuaskan, 8.Tidak tahu)
  - `epu01c`: Kualitas dan perilaku guru di sekolah ini — categorical (1.Sangat belum memuaskan, 2.Belum memuaskan, 3.Memuaskan, 4.Sangat memuaskan, 8.Tidak tahu)
  - `epu01d`: Dukungan orang tua bagi pendidikan siswa di sekolah ini — categorical (1.Sangat belum memuaskan, 2.Belum memuaskan, 3.Memuaskan, 4.Sangat memuaskan, 8.Tidak tahu)
  - `epu01e`: Dukungan masyarakat sekitar bagi sekolah ini — categorical (1.Sangat belum memuaskan, 2.Belum memuaskan, 3.Memuaskan, 4.Sangat memuaskan, 8.Tidak tahu)
  - `epu01f`: Dukungan Dinas Pendidikan Kabupaten/Kota/Kecamatan bagi sekolah ini — categorical (1.Sangat belum memuaskan, 2.Belum memuaskan, 3.Memuaskan, 4.Sangat memuaskan, 8.Tidak tahu)
  - `epu02`: Para orang tua/wali murid mengeluarkan biaya pendidikan anak yang harus dibayark — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `epu03`: Bagaimanakah perbandingan biaya yang harus dikeluarkan oleh para orang tua murid — categorical (1.      Tidak sebanding dengan kualitasnya, biaya terlalu murah, 2.      Sebanding dengan kualitasnya, 3.      Tidak sebanding dengan kualitasnya, biaya terlalu mahal, 8.Tidak tahu)

#### e_ra.dta
- **Description**: Survey Data: Module E, Section RA
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `era01`: Apakah Ibu/Bapak diundang/diajak ikut dalam pertemuan resmi atau rapat penyusuna — categorical (1.Ya, 3.Tidak)
  - `era02`: Apakah Ibu/Bapak hadir dalam rapat penyusunan tersebut? — categorical (1.Ya, 3.Tidak)
  - `era03`: Siapa saja yang hadir dalam rapat/pertemuan tersebut? — string
  - `era03oth`: Siapa saja yang hadir dalam rapat/pertemuan tersebut?#others — string
  - `era04`: PEWAWANCARA PERIKSA: APAKAH ADA JAWABAN — categorical (1.Ya, 3.Tidak)
  - `era05`: Siapa saja pengurus/anggota Komite Sekolah yang hadir dalam rapat penyusunan ter — string
  - `era06a`: Peserta rapat diberi kesempatan untuk memberikan usulan/masukan atas RAPBS/RKAS — categorical (1.Ya, 3.Tidak)
  - `era06b`: Ada usulan yang muncul dari peserta rapat — categorical (1.Ya, 3.Tidak)
  - `era06c`: Ada usulan yang diterima dan dimasukkan ke dalam RAPBS/RKAS 2016/2017? — categorical (1.Ya, 3.Tidak)
  - `era07`: Apakah Komite Sekolah dimintai persetujuan oleh Kepala Sekolah sebelum RAPBS/RKA — categorical (1.Ya, 3.Tidak)
  - `era08`: Apakah Komite Sekolah mengusulkan penyempurnaan atau perubahan pada RAPBS/RKAS t — categorical (1.Ya, 3.Tidak)
  - `era09`: Penyempurnaan/perubahan seperti apa? — string
  - `era09oth`: Penyempurnaan/perubahan seperti apa? #others — string
  - `era10`: Apakah usulan dari Komite Sekolah tersebut diterima dan dimasukkan ke dalam RAPB — categorical (1.Ya semua usulan, 2.Ya sebagian, 3.Tidak ada yang diterima)
  - `era11`: Apakah Komite Sekolah menyetujui RAPBS/RKAS 2016/2017 hasil rapat penyusunan ter — categorical (1.Ya, 3.Tidak)
  - `era12`: Apakah RAPBS/RKAS 2016/2017 disetujui/disahkan dalam sebuah rapat? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `era13`: Apakah rapat pengesahan RAPBS/RKAS tersebut [RA12] sama dengan rapat penyusunan — categorical (1.Ya, 3.Tidak)
  - `era14`: Apakah Ibu/Bapak diundang dalam rapat pengesahan tersebut? — categorical (1.Ya, 3.Tidak)
  - `era15`: Apakah Ibu/Bapak hadir dalam rapat pengesahan tersebut? — categorical (1.Ya, 3.Tidak)
  - `era16`: Siapa saja yang hadir dalam rapat pengesahan tersebut? — string
  - `era16oth`: Siapa saja yang hadir dalam rapat pengesahan tersebut?#others — string
  - `era17`: PEWAWANCARA PERIKSA: APAKAH ADA JAWABAN — categorical (1.Ya, 3.Tidak)
  - `era18`: Siapa saja pengurus/anggota Komite Sekolah yang hadir dalam rapat pengesahan ter — string

#### e_ri.dta
- **Description**: Survey Data: Module E, Section RI
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `eri01`: Apakah Ibu/Bapak melakukan pertemuan internal dengan anggota Komite Sekolah untu — categorical (1.Ya, 3.Tidak)
  - `eri02`: Berapa kali pertemuan internal tersebut diadakan? — numeric
  - `eri03`: Apakah Ibu/Bapak mengadakan pertemuan internal dengan hanya para anggota komite — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `eri04`: Berapa kali pertemuan internal tersebut diadakan? — numeric
  - `eri05`: Apakah pertemuan internal tersebut pernah menghasilkan usulan/masukan bagi sekol — categorical (1.Ya, 3.Tidak)
  - `eri06`: Apakah usulan/masukan tersebut atas inisiatif Komite Sekolah sendiri, atau karen — categorical (1.Selalu atas permintaan kepala sekolah, 2.Kadang-kadang atas inisiatif komite sendiri, 3.Selalu atasi inisiatif komite sendiri)
  - `eri07`: Dari hasil pertemuan internal tersebut, usulan/masukan apa yang pernah diberikan — string
  - `eri07oth`: Dari hasil pertemuan internal tersebut, usulan/masukan apa yang pernah diberikan — string
  - `eri08`: Apakah ada yang dijalankan oleh sekolah? — categorical (1.Ya, 3.Tidak)
  - `eri09`: Usulan mana sajakah yang dijalankan oleh sekolah? — string
  - `eri09oth`: Usulan mana sajakah yang dijalankan oleh sekolah?#others — string
  - `eri10`: Apakah hasil-hasil pertemuan tersebut dicatat? — categorical (1.Ya, 3.Tidak)

#### e_rk.dta
- **Description**: Survey Data: Module E, Section RK
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `erk01`: apakah Ibu/Bapak melakukan pertemuan dengan Kepala Sekolah untuk membahas masala — categorical (1.Ya, 3.Tidak)
  - `erk02`: Berapa kali pertemuan tersebut diadakan? — numeric
  - `erk03`: apakah Ibu/Bapak melakukan pertemuan untuk membahas masalah sekolah — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `erk04`: Berapa kali pertemuan tanpa orang tua/wali siswa tersebut diadakan? — numeric
  - `erk05`: Atas inisiatif siapa pertemuan tanpa orang tua siswa tersebut diadakan? — categorical (1.Semuanya kepala sekolah, 2.Semuanya komite sekolah, 3.Sebagian kepala sekolah,sebagian komite sekolah)
  - `erk05oth`: Atas inisiatif siapa pertemuan tanpa orang tua siswa tersebut diadakan?#others — string
  - `erk06a`: Peserta pertemuan diberi kesempatan untuk memberikan usulan/masukan — categorical (1.Ya, 3.Tidak)
  - `erk06b`: Ada usulan yang muncul dari peserta pertemuan — categorical (1.Ya, 3.Tidak)
  - `erk06c`: Ada usulan yang dijalankan oleh Kepala Sekolah? — categorical (1.Ya, 3.Tidak)
  - `erk07`: Apakah hasil-hasil rapat tersebut dicatat? — categorical (1.Ya, 3.Tidak)

#### e_ro.dta
- **Description**: Survey Data: Module E, Section RO
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ero01`: Apakah Ibu/Bapak pernah mengadakan pertemuan dengan Kepala Sekolah, pengurus Kom — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ero02`: Berapa kali pertemuan tersebut diadakan? — numeric
  - `ero03`: Atas inisiatif siapa pertemuan tersebut diadakan? — categorical (1.Semuanya kepala sekolah, 2.Semuanya komite sekolah, 3.Sebagian kepala sekolah,sebagian komite sekolah, 5.Lainnya)
  - `ero03oth`: Atas inisiatif siapa pertemuan tersebut diadakan?#others — string
  - `ero06`: Apakah hasil-hasil rapat tersebut dicatat? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)

#### e_ro04.dta
- **Description**: Survey Data: Module E, Section RO part 2
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ero04type`: Hal-hal yang di bahas selama pertemuan — string
  - `ero04`: Apakah [...] pernah dibahas? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ero04tyoth`: Apakah [...] pernah dibahas?#others — string

#### e_ro05.dta
- **Description**: Survey Data: Module E, Section RO part 3
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ero05type`: Hal-hal yang dilakukan selama pertemuan — string
  - `ero05`: Dalam pertemuan tersebut, apakah [...]? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)

#### e_rt.dta
- **Description**: Survey Data: Module E, Section RT
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ert01`: Apakah Ibu/Bapak mengadakan pertemuan hanya dengan orang tua/wali siswa saja... — categorical (1.Ya, 3.Tidak)
  - `ert02`: Berapa kali pertemuan tersebut diadakan? — numeric
  - `ert03`: Apakah hasil-hasil pertemuan tersebut dicatat? — categorical (1.Ya, 3.Tidak)

#### e_hn.dta
- **Description**: Survey Data: Module E, Section HN
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `REC_TYPE`:  — string
  - `ehn01`: Sepengetahuan Ibu/Bapak, apakah desa ini memiliki Badan Perwakilan Desa (BPD)? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehn02x`: Apakah Ibu/Bapak tahu nama Ketua BPD tersebut?#option — categorical (1.Ya,nama___, 3.Tidak)
  - `ehn02`: Apakah Ibu/Bapak tahu nama Ketua BPD tersebut? — string
  - `ehn03`: Apakah Ibu/Bapak tahu nama-nama anggota (selain ketua) BPD tersebut? — categorical (1.Tidak sama sekali, 2.Hanya sebagian kecil, 3.Ya,sebagian besar, 4.Ya,semua anggota)
  - `ehn04`: Apakah Ibu/Bapak kenal dengan Ketua atau anggota BPD? — categorical (1.Tidak sama sekali, 2.Hanya sebagian kecil, 3.Ya,sebagian besar, 4.Ya,semua anggota)
  - `ehn05`: Selama tahun 2015, apakah sekolah ini memiliki kerja sama dengan BPD? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehn06`: Seperti apa saja bentuk kerja sama yang pernah dilakukan tersebut? — string
  - `ehn06oth`: Seperti apa saja bentuk kerja sama yang pernah dilakukan tersebut? #others — string
  - `ehn07`: Menurut Ibu/Bapak, apakah BPD di desa ini sudah berfungsi? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehn08`: Menurut Ibu/Bapak, seberapa besar kepedulian BPD pada pendidikan di desa ini? — categorical (1.Sangat kurang, 2.Kurang, 3.Besar, 4.Sangat besar, 8.Tidak tahu)

#### e_hn_1_.dta
- **Description**: Survey Data: Module E, Section HN (Alternative)
- **Cases**: 235
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `eea`: Village ID — string
  - `escid`: School ID — string
  - `ehn01`: Sepengetahuan Ibu/Bapak, apakah desa ini memiliki Badan Perwakilan Desa (BPD)? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehn02x`: Apakah Ibu/Bapak tahu nama Ketua BPD tersebut?#option — categorical (1.Ya,nama___, 3.Tidak)
  - `ehn02`: Apakah Ibu/Bapak tahu nama Ketua BPD tersebut? — string
  - `ehn03`: Apakah Ibu/Bapak tahu nama-nama anggota (selain ketua) BPD tersebut? — categorical (1.Tidak sama sekali, 2.Hanya sebagian kecil, 3.Ya,sebagian besar, 4.Ya,semua anggota)
  - `ehn04`: Apakah Ibu/Bapak kenal dengan Ketua atau anggota BPD? — categorical (1.Tidak sama sekali, 2.Hanya sebagian kecil, 3.Ya,sebagian besar, 4.Ya,semua anggota)
  - `ehn05`: Selama tahun 2015, apakah sekolah ini memiliki kerja sama dengan BPD? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehn06`: Seperti apa saja bentuk kerja sama yang pernah dilakukan tersebut? — string
  - `ehn06oth`: Seperti apa saja bentuk kerja sama yang pernah dilakukan tersebut? #others — string
  - `ehn07`: Menurut Ibu/Bapak, apakah BPD di desa ini sudah berfungsi? — categorical (1.Ya, 3.Tidak, 8.Tidak tahu)
  - `ehn08`: Menurut Ibu/Bapak, seberapa besar kepedulian BPD pada pendidikan di desa ini? — categorical (1.Sangat kurang, 2.Kurang, 3.Besar, 4.Sangat besar, 8.Tidak tahu)


### Module F: [Module F Description]

#### f_cov.dta
- **Description**: Survey Data: Module F, Section Cover
- **Cases**: 270
- **Variables**: 40
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `fcov01a`: Status sekolah — categorical (1.Negeri, 3.Swasta)
  - `fcov02a1`: Code Pewawancara — string
  - `fcov02b1`: Code Editor — string
  - `fcov02c1`: Code Supervisor — string
  - `ftk`: Total Kunjungan — numeric
  - `fcov03a_1`: Tanggal Kunjungan 1 — numeric
  - `fcov03b_1`: Bulan Kunjungan 1 — numeric
  - `fcov03c_1`: Tahun Kunjungan 1 — numeric
  - `fcov04a_1`: Jam mulai kunjungan 1 — numeric
  - `fcov04b_1`: Menit mulai kunjungan 1 — numeric
  - `fcov04c_1`: Jam selesai kunjungan 1 — numeric
  - `fcov04d_1`: Menit selesai kunjungan 1 — numeric
  - `fcov05_1`: Hasil kunjungan 1 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `fcov06_1`: Alasan untuk COV05=3 kunjungan 1 — categorical (1. Tidak ada di tempat / Tidak ditemukan, 2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `fcov03a_2`: Tanggal Kunjungan 2 — numeric
  - `fcov03b_2`: Bulan Kunjungan 2 — numeric
  - `fcov03c_2`: Tahun Kunjungan 2 — numeric
  - `fcov04a_2`: Jam mulai kunjungan 2 — numeric
  - `fcov04b_2`: Menit mulai kunjungan 2 — numeric
  - `fcov04c_2`: Jam selesai kunjungan 2 — numeric
  - `fcov04d_2`: Menit selesai kunjungan 2 — numeric
  - `fcov05_2`: Hasil kunjungan 2 — categorical (1. Selesai, 3. Tidak/Belum selesai)
  - `fcov06_2`: Alasan untuk COV05=3 kunjungan 2 — categorical (2. Tidak ada waktu / Ada keperluan lain / Sibuk / Janji wawancara di lain waktu)
  - `fcov03a_3`: Tanggal Kunjungan 3 — numeric
  - `fcov03b_3`: Bulan Kunjungan 3 — numeric
  - `fcov03c_3`: Tahun Kunjungan 3 — numeric
  - `fcov04a_3`: Jam mulai kunjungan 3 — numeric
  - `fcov04b_3`: Menit mulai kunjungan 3 — numeric
  - `fcov04c_3`: Jam selesai kunjungan 3 — numeric
  - `fcov04d_3`: Menit selesai kunjungan 3 — numeric
  - `fcov05_3`: Hasil kunjungan 3 — categorical (1. Selesai)
  - `fcov06_3`: Alasan untuk COV05=3 kunjungan 3 — categorical (no labels)
  - `fcov06c`: ACOV4C — categorical (1.Ya, 3.Tidak)
  - `fcov07a`: Observasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `fcov07b`: Verifikasi oleh Supervisor — categorical (1. Ya, 3. Tidak)
  - `fcov08`: Pemeriksaan oleh Supervisor — categorical (1. Diperiksa tanpa kesalahan, 2. Diperiksa dan dikoreksi, 3. Tidak diperiksa,__)
  - `fcov08_ot`: Lainnya,___ — string
  - `fcov09`: Pemeriksaan oleh Editor — categorical (2. Data dientri dan dikoreksi)
  - `fcov09_ot`: Lainnya,___ — string

#### f_cp.dta
- **Description**: Survey Data: Module F, Section CP part 1
- **Cases**: 270
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `fnote1`: Interview note — string
  - `fnote2`: Interview note — string
  - `fnote3`: Interview note — string
  - `fnote4`: Interview note — string
  - `fnote5`: Interview note — string
  - `fnote6`: Interview note — string
  - `fnote7`: Interview note — string
  - `fnote8`: Interview note — string
  - `fnote9`: Interview note — string
  - `fnote10`: Interview note — string
  - `fnote11`: Interview note — string
  - `fnote12`: Interview note — string
  - `fnote13`: Interview note — string
  - `fnote14`: Interview note — string
  - `fnote15`: Interview note — string

#### f_cp01.dta
- **Description**: Survey Data: Module F, Section CP part 2
- **Cases**: 270
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `fcp01`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara? — categorical (01.Indonesia)
  - `fcp01oth`: Bahasa apa yang digunakan pada keseluruhan/sebagian besar wawancara?#others — string
  - `fcp02`: Bahasa lain apa yang digunakan? — string
  - `fcp02oth`: Bahasa lain apa yang digunakan?#others — string
  - `fcp03`: Siapa saja (orang lain) selain responden yang hadir pada saat wawancara berlangs — string
  - `fcp03oth`: Siapa saja (orang lain) selain responden yang hadir pada saat wawancara berlangs — string
  - `fcp04`: Bagaimana penilaian enumerator terhadap ketepatan jawaban responden? — categorical (1.Sangat baik, 2.Baik, 3.Tidak baik)
  - `fcp05`: Apakah setelah tiba di sekolah, enumerator masih harus menunggu sampai kegiatan — categorical (1.Ya, 3.Tidak)
  - `fcp06`: Berapa lama enumerator harus menunggu sampai kegiatan belajar mengajar berlangsu — numeric

#### f_fp.dta
- **Description**: Survey Data: Module F, Section FP
- **Cases**: 270
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village id — string
  - `fid`: SchoolID (Sequence) — string
  - `ffp01type`: Jenis Fasilitas Pendukung — string
  - `ffp01`: Ketersediaan Fasilitas [...] — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `ffp02`: Kecukupan fasilitas [...] — categorical (1.Mencukupi, 3.Tidak mencukupi)
  - `ffp03`: Berapa jumlah [...]? — numeric
  - `ffp04`: Bagaimanakah kondisi* fasilitas [...] — categorical (1. Sangat tidak layak/memadai, 2. Tidak layak/memadai, 3. Kurang layak/memadai,  4. Layak/memadai, 5. Sangat layak/memadai, 9.Missing)
  - `ffp01tyoth`: Jenis Fasilitas Pendukung Lainnya — string

#### f_ft.dta
- **Description**: Survey Data: Module F, Section FT
- **Cases**: 270
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `fft01type`: Jenis Fasilitas Teknis — string
  - `fft01`: Ketersediaan Fasilitas [ — categorical (1.Ya, 3.Tidak)
  - `fft02`: Kecukupan Fasilitas — categorical (1.Mencukupi, 3.Tidak mencukupi)
  - `fft03`: Jumlah Fasilitas [ — numeric
  - `fft04`: Kondisi Fasilitas [ — categorical (1.Sangat tidak layak/memadai, 2.Tidak layak/memadai, 3.Kurang layak/memadai, 4.Layak/memadai, 5.Sangat layak/memadai)

#### f_ft1.dta
- **Description**: Survey Data: Module F, Section FT part 2
- **Cases**: 270
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `ffti01type`: Buku yang dimiliki oleh sekolah (perkiraan responden) — string
  - `ffti01`: Ketersediaan Fasilitas [ — categorical (1.Ya, 3.Tidak)
  - `ffti02`: Kecukupan Fasilitas — categorical (1.Mencukupi, 3.Tidak mencukupi)
  - `ffti03`: Jumlah Fasilitas [ — numeric
  - `ffti04`: Kondisi Fasilitas [ — categorical (no labels)

#### f_ftj.dta
- **Description**: Survey Data: Module F, Section FTJ
- **Cases**: 270
- **Variables**: 17
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `fftj01type`: Jenis Fasilitas Teknis — string
  - `fftj01`: Ketersediaan Fasilitas [ — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `fftj02`: Kecukupan Fasilitas [...] — categorical (1.Mencukupi, 3.Tidak mencukupi)
  - `fftj03`: Jumlah Fasilitas [ — numeric
  - `fftj04`: Kondisi Fasilitas [ — categorical (1.Sangat tidak layak/memadai, 2.Tidak layak/memadai, 3.Kurang layak/memadai, 4.Layak/memadai, 5.Sangat layak/memadai)
  - `fft01tyoth`: Jenis Fasiltas Lainnya — string

#### f_gd.dta
- **Description**: Survey Data: Module F, Section GD
- **Cases**: 2301
- **Variables**: 13
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: Teacher ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `fgd01`: Sequence Teacher(TeacherID) — numeric
  - `fgd03`: Mata Pelajaran apa yang diajarkan  Guru [...]? — string
  - `fgd03oth`: Mata Pelajaran apa yang diajarkan  Guru [...]?#others — string
  - `fgd04`: Apakah Guru [...] Dijadwalkan Hadir di Sekolah hari ini? — categorical (1.Ya, 3.Tidak)
  - `fgd05`: Apakah Guru [...] Dijadwalkan Mengajar hari ini? — categorical (1.Ya, 3.Tidak)
  - `fgd06`: Di Kelas berapa saja Guru [...] mengajar hari ini? — string
  - `fgd07`: Selain sebagai Guru apa Peran Tambahan Guru [ — string
  - `fgd07oth`: Selain sebagai Guru apa Peran Tambahan Guru [ — string

#### f_gd8.dta
- **Description**: Survey Data: Module F, Section GD part 2
- **Cases**: 2301
- **Variables**: 13
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `fgd08`: PEWAWANCARA PERIKSA TABEL 2.1 KOLOM GD.3 — categorical (1.Ya, 3.Tidak)
  - `fgd09`: Apa posisi/jabatan dari orang lain selain guru tersebut? — string
  - `fgd09oth`: Apa posisi/jabatan dari orang lain selain guru tersebut?#others — string
  - `fgd10`: Apakah orang lain tersebut memiliki jadwal mengajar yang tetap dalam semester in — categorical (1.Ya, 3.Tidak)
  - `fgd11`: Berapa sering orang lain tersebut mengajar di kelas dalam semester ini? — string
  - `fgd110th`: Berapa sering orang lain tersebut mengajar di kelas dalam semester ini?#others — string

#### f_gd_upd.dta
- **Description**: Survey Data: Module F, Section GD part 3
- **Cases**: 2301
- **Variables**: 13
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `teacherid_new`: Teacher ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `fgd01`: Sequence Teacher(TeacherID) — numeric
  - `fgd03`: Mata Pelajaran apa yang diajarkan  Guru [...]? — string
  - `fgd03oth`: Mata Pelajaran apa yang diajarkan  Guru [...]?#others — string
  - `fgd04`: Apakah Guru [...] Dijadwalkan Hadir di Sekolah hari ini? — categorical (1.Ya, 3.Tidak)
  - `fgd05`: Apakah Guru [...] Dijadwalkan Mengajar hari ini? — categorical (1.Ya, 3.Tidak)
  - `fgd06`: Di Kelas berapa saja Guru [...] mengajar hari ini? — string
  - `fgd07`: Selain sebagai Guru apa Peran Tambahan Guru [ — string
  - `fgd07oth`: Selain sebagai Guru apa Peran Tambahan Guru [ — string

#### f_gh.dta
- **Description**: Survey Data: Module F, Section GH
- **Cases**: 2196
- **Variables**: 25
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `fghno`: Sequence — numeric
  - `fgh01`: No Urut Guru — numeric
  - `fgh03`: Apakah Guru dijadwalkan mengajar saat jam pengamatan? — categorical (1.Ya, 3.Tidak)
  - `fgh04`: Lokasi Kegiatan Guru? — categorical (1.Di dalam ruang kelas, 2.Diluar ruang kelas, 3.Di luar sekolah)
  - `fgh05`: Apa Aktivitas Guru? — categorical (1.Mengajar, 2.Kegiatan akademis lain, 3.Kegiatan administratif terkait sekolah, 4.Istirahat)
  - `fgh05oth`: Apa Aktivitas Guru?#others — string
  - `fgh061`: Apa Alasan Tidak di Sekolah? — categorical (01.Melakukan tugas terkait  tugas sekolah, 02.Melakukan tugas tidak terkait sekolah, 03. Sakit, 04. Merawat anggota keluarga yang sakit, 05. Menempuh pendidikan/kuliah, 06. Diperkirakan datang terlambat, 07. Jam mengajarnya belum mulai, 08.Pulang lebih cepat, 09.Jam mengajar sudah selesai, 10.Cuti, 95.Lainnya_________, 98. TIDAK TAHU, 99.Missing)
  - `fgh061oth`: Apa Alasan Tidak di Sekolah?#others — string
  - `fgh062`: Apa Alasan Tidak di Sekolah? — categorical (01.Melakukan tugas terkait  tugas sekolah, 02.Melakukan tugas tidak terkait sekolah, 03. Sakit, 04. Merawat anggota keluarga yang sakit, 06. Diperkirakan datang terlambat, 96.TB, 98. TIDAK TAHU)
  - `fgh062oth`: Apa Alasan Tidak di Sekolah?#others — string
  - `fgh071`: Kode Penjelasan Jawaban GH.6 — categorical (1.Menghadiri rapat, 2.Mengikuti pelatihan, 3.Menghadiri konferensi/seminar/workshop, 4.Mengambil bahan/alat belajar, 5.Mengambil gaji, 6.Mengerjakan kegiatan terkait administrasi, 7.Mengawas ujian, 95.Lainnya, 96.0, 98.0, 99.Missing)
  - `fgh071oth`: Kode Penjelasan Jawaban GH.6#others — string
  - `fgh072`: Kode Penjelasan Jawaban GH.6 — categorical (1.Menghadiri rapat, 2.Mengikuti pelatihan, 5.Mengambil gaji, 6.Mengerjakan kegiatan terkait administrasi, 95.Lainnya, 96.0, 98.0, 99.Missing)
  - `fgh072oth`: Kode Penjelasan Jawaban GH.6#others — string
  - `fgh081`: Dimanakah lokasi [GH.7]? — categorical (1. Desa yang sama dengan lokasi sekolah, 2. Desa berbeda dengan lokasi sekolah, ..., 3. Kecamatan dimana ibukota kabupaten berada, 4. Kecamatan berbeda dengan lokasi sekolah..., 5. Kabupaten berbeda dengan lokasi sekolah..., 6. Provinsi lain, sebutkan______________, 96. TIDAK BERLAKU, 98. TIDAK TAHU)
  - `fgh081oth`: Dimanakah lokasi [GH.7]?#others — string
  - `fgh082`: Dimanakah lokasi [GH.7]? — categorical (1. Desa yang sama dengan lokasi sekolah, 2. Desa berbeda dengan lokasi sekolah, ..., 3. Kecamatan dimana ibukota kabupaten berada, 4. Kecamatan berbeda dengan lokasi sekolah..., 5. Kabupaten berbeda dengan lokasi sekolah..., 6. Provinsi lain, sebutkan______________, 96. TIDAK BERLAKU, 98. TIDAK TAHU, 99.Missing)
  - `fgh082oth`: Dimanakah lokasi [GH.7]?#others — string
  - `fgh091`: Adakah dokumen pendukung ketidakhadiran yang diberikan kepada Kepala Sekolah unt — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu)
  - `fgh092`: Adakah dokumen pendukung ketidakhadiran yang diberikan kepada Kepala Sekolah unt — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku, 8.Tidak tahu, 9.Missing)
  - `fgh10`: Berapa Total Hari Guru Tidak Hadir sejak hari terakhir Guru hadir di sekolah? — numeric

#### f_jm.dta
- **Description**: Survey Data: Module F, Section JM
- **Cases**: 1750
- **Variables**: 14
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: SchoolID (Sequence) — string
  - `fjmno`: Sequence — numeric
  - `fjm01`: Rombel — string
  - `fjm02a`: Jumlah Murid laki-laki yang Terdaftar — numeric
  - `fjm02b`: Jumlah Murid perempuan yang Terdaftar — numeric
  - `fjm02c`: Jumlah Total Murid yang Terdaftar — numeric
  - `fjm03a`: Jumlah Murid laki-laki yang Tidak Hadir — numeric
  - `fjm03b`: Jumlah Murid perempuan yang Tidak Hadir — numeric
  - `fjm03c`: Jumlah Total Murid yang Tidak Hadir — numeric
  - `fjm04`: Alasan Terbanyak Ketidakhadiran Murid — categorical (01.Sakit, 02.Ikut membantu orang tua mencari nafkah, 03.Menjaga rumah, 04.Ikut orang tua dalam acara keluarga, 05.Pindah tempat tinggal untuk sementara waktu, 95.Lainnya, 96.Semua murid hadir, 98.Tidak ada informasi, 99.Missing)
  - `fjm04oth`: Alasan Terbanyak Ketidakhadiran Murid #others — string

#### f_lk.dta
- **Description**: Survey Data: Module F, Section LK
- **Cases**: 270
- **Variables**: 11
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `flk01cd`: Code Propinsi — numeric
  - `flk02cd`: Code Kabupaten/Kota — numeric
  - `flk03cd`: Code Kecamatan — numeric
  - `flk04cd`: Code Kel/Desa — numeric
  - `flk08x`: Telepon — categorical (6. Tidak ada)
  - `flk09x`: hp — numeric
  - `flk10`: npsn — string

#### f_ok.dta
- **Description**: Survey Data: Module F, Section OK
- **Cases**: 270
- **Variables**: 42
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `fok01a`: JAM MULAI MELAKUKAN OBSERVASI KELAS#jam — categorical (7, 8, 9, 10, 13)
  - `fok01b`: JAM MULAI MELAKUKAN OBSERVASI KELAS#menit — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 40, 41, 42, 43, 45, 46, 47, 48, 50, 51, 52, 53, 54, 55, 56, 58, 59)
  - `frbrow`: Jumlah baris terisi seksi RB — numeric
  - `fok02_a`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_b`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_c`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_d`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_e`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_f`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_g`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_h`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_i`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_j`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_k`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_l`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_m`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok02_n`: Catatan mengenai kegiatan murid saat tidak ada guru di kelas — string
  - `fok03a`: JAM SELESAI MELAKUKAN OBSERVASI KELAS#jam — categorical (7, 8, 9, 10, 13)
  - `fok03b`: JAM SELESAI MELAKUKAN OBSERVASI KELAS#menit — categorical (0, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 57, 58, 59)
  - `fgd00`: SIAPAKAH YANG MENJADI RESPONDEN DALAM MELENGKAPI TABEL 2.1? — string
  - `fgd00oth`: SIAPAKAH YANG MENJADI RESPONDEN DALAM MELENGKAPI TABEL 2.1?#others — string
  - `fgdrow`: Jumlah baris terisi pada seksi GD — numeric
  - `fog1a`: JAM MULAI MELAKUKAN OBSERVASI GURU pada tabel 2.2#jam — categorical (7, 8, 9, 10, 13)
  - `fog1b`: JAM MULAI MELAKUKAN OBSERVASI GURU pada tabel 2.2#menit — categorical (0, 1, 2, 3, 5, 6, 7, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 44, 45, 46, 47, 48, 49, 50, 51, 52, 54, 55, 56, 57, 59)
  - `fghrow`: Jumlah baris yang terisi pada seksi GH — numeric
  - `fog2a`: JAM SELESAI MELAKUKAN OBSERVASI GURU#jam — categorical (7, 8, 9, 10, 11, 13)
  - `fog2b`: JAM SELESAI MELAKUKAN OBSERVASI GURU#menit — categorical (0, 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59)
  - `fsg00`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 2.4 — string
  - `fsg00oth`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 2.4#others — string
  - `fsgrow`: Jumlah baris terisi pada tabel 2.4 (SG) — numeric
  - `fpg00`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 2.5 — string
  - `fpg00oth`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 2.5#others — string
  - `fpgrow`: Jumlah baris terisi pada btabel 2.5(PG) — numeric
  - `fjm00`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 3.1 — string
  - `fjm00oth`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 3.1#others — string
  - `fjmrow`: Jumlah Baris terisi pada tabel 3.1(JM) — numeric
  - `fft00`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 3.2 — string
  - `fft00oth`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 3.2#others — string

#### f_pg.dta
- **Description**: Survey Data: Module F, Section PG
- **Cases**: 2297
- **Variables**: 18
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `fpg01`: Sequence Teacher(TeacherID) — numeric
  - `fpg03`: Status Kepegawaian Guru — categorical (01.Guru Tetap (PNS/CPNS), 02.Guru Tetap Yayasan, 03.Guru Kontrak Provinsi, 04.Guru Kontrak Kabupaten, 05.Guru Honorer Sekolah, 06.Guru Tidak Tetap Yayasan, 08.Guru Honorer Masyarakat, 95.Lainnya (sebutkan),_______)
  - `fpg03oth`: Status Kepegawaian Guru#others — string
  - `fpg04`: Golongan PNS — string
  - `fpg05a`: NUPTK Guru — string
  - `fpg05b`: NUPTK Guru — string
  - `fpg05c`: NUPTK Guru — string
  - `fpg05d`: NUPTK Guru — string
  - `fpg05e`: NUPTK Guru — string
  - `fpg05f`: NUPTK Guru — string
  - `fpg06`: Status Sertifikasi — categorical (1.Sudah sertifikasi, 3.Belum sertifikasi)
  - `fpg07`: Apakah Guru Menerima Tunjangan Profesi Tahun 2016? — categorical (1.Menerima, 3.Tidak menerima)
  - `fpg08`: Apakah Guru Menerima Tunjangan Khusus Tahun 2016 — categorical (1.Menerima, 3.Tidak menerima, 8.Tidak tahu)
  - `fpg09`: Apakah Guru Menerima Tunjangan Tambahan Penghasilan  dari APBD pada tahun 2016? — categorical (1.Menerima, 3.Tidak menerima, 8.Tidak tahu)

#### f_rb.dta
- **Description**: Survey Data: Module F, Section RB
- **Cases**: 1747
- **Variables**: 14
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `frb0no`: Sequence — numeric
  - `frb01`: Tulis Semua Rombongan Belajar — string
  - `frb02`: Apakah Ada Guru di Kelas? — categorical (1.Ya, 3.Tidak, 6.Seklah Filial, 7.Sekolah petang, 9.Missing)
  - `frb03id`: Siapa Nama Guru yang Sedang Berada di Kelas?#IDGuru — numeric
  - `frb04`: Apakah Kelas digabung dengan Kelas/ Rombel lain? — categorical (1.Ya, 3.Tidak, 9.Missing)
  - `frb05`: Apakah aktivitas murid saat Observasi dilakukan? — categorical (1.Sesi belajar, 2.Kerja kelompok, 3.Kerja individual, 4.Ujian, 5.Tidak ada aktivitas, 6.Seluruh murid di rombongan, 9.Missing)
  - `frb06`: Berapakah Jumlah Murid di Rombel ini Saat Observasi? — numeric
  - `frb07x`: Apakah Guru Kembali Sebelum Akhir Observasi?#option — categorical (1.Ya, 3.Tidak, 6.Tidak berlaku, 9.Missing)
  - `frb07id`: Apakah Guru Kembali Sebelum Akhir Observasi?#IDGuru — numeric
  - `frb08id`: Siapakah Guru yang dijadwalkan mengajar di Rombongan Belajar tesebut#IDGuru — numeric

#### f_sg.dta
- **Description**: Survey Data: Module F, Section SG
- **Cases**: 2297
- **Variables**: 14
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: VillageID — string
  - `fid`: SchoolID (Sequence) — string
  - `fsg01`: Sequence Teacher(TeacherID) — numeric
  - `fsg03`: Usia (Tahun) — numeric
  - `fsg04`: Jenis Kelamin — categorical (1.Laki-laki, 3.Perempuan)
  - `fsg05`: Status Perkawinan — categorical (1.Belum Menikah, 2. Menikah, 3.Cerai Hidup, 4.Cerai Mati)
  - `fsg06`: Pendidikan Tertinggi — categorical (1.Di bawah SLTA/MA, 2.Tamat SLTA/MA, 3.Diploma 1 (D1), 4.Diploma 2 (D2), 5.Diploma 3 (D3), 6.Strata satu (S1), 7.Strata dua (S2))
  - `fsg07`: Jurusan Pendidikan — categorical (1.Jurusan pendidikan, 3.Bukan jurusan pendidikan)
  - `fsg08`: Dimana Guru biasanya tinggal dalam 6 bulan terakhir? — categorical (1.Di desa/kampung/kelurahan yang sama dengan lokasi sekolah, 2.Di desa/kampung/kelurahan yang berbeda dengan lokasi sekolah, ..., 3.Di kecamatan yang berbeda dengan lokasi sekolah, namun masih dalam satu kabupaten, 4.Di kabupaten yang berbeda dengan lokasi sekolah, namun masih dalam satu provinsi, 5.Provinsi lain, sebutkan_____________)
  - `fsg08oth`: Dimana Guru biasanya tinggal dalam 6 bulan terakhir?#others — string
  - `fsg09`: Jarak tempuh [SG.8] ke sekolah (km) — numeric
  - `fsg10`: Waktu tempuh [SG.8] ke sekolah (menit) — numeric

#### f_un.dta
- **Description**: Survey Data: Module F, Section UN
- **Cases**: 270
- **Variables**: 16
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `fwilcah`: Village ID — string
  - `fid`: School ID — string
  - `fun00`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 3.2 — string
  - `fun00oth`: PEWAWANCARA PERIKSA SIAPA RESPONDEN UNTUK MENGISI TABEL 3.2#Others — string
  - `fun01a`: Berapa jumlah murid laki-laki di kelas 6 pada tahun ajaran 2015/2016? — numeric
  - `fun01b`: Berapa jumlah murid perempuan di kelas 6 pada tahun ajaran 2015/2016? — numeric
  - `fun01c`: Berapa jumlah total murid di kelas 6 pada tahun ajaran 2015/2016? — numeric
  - `fun02a`: Berapa rata-rata Nilai Bahasa Indonesia yang dicapai oleh murid di sekolah ini p — numeric
  - `fun02b`: Berapa rata-rata Nilai Matematika yang dicapai oleh murid di sekolah ini pada Uj — numeric
  - `fun02c`: Berapa rata-rata Nilai IPA yang dicapai oleh murid di sekolah ini pada Ujian Sek — numeric
  - `fun02d`: Berapa Total rata-rata tiga mata pelajaran di sekolah ini pada Ujian Sekolah 201 — numeric
  - `fun03a`: Berapa jumlah murid laki-laki lulus sekolah pada tahun ajaran 2015/2016? — numeric
  - `fun03b`: Berapa jumlah murid perempuan lulus sekolah pada tahun ajaran 2015/2016? — numeric
  - `fun03c`: Berapa jumlah total murid lulus sekolah pada tahun ajaran 2015/2016? — numeric


### Module H: Student Information

#### h_cov.dta
- **Description**: Survey Data: Module H (Student Information), Section Cover
- **Cases**: 270
- **Variables**: 6
- **Variables**: *[To be populated from data dictionary]*

#### h_data.dta
- **Description**: Survey Data: Module H (Student Information) Data
- **Cases**: 28790
- **Variables**: 16
- **Variables**:
  - `studentid_new`: New Student ID (identifier, string)
  - `villageid_new`: New Village ID (identifier, string)
  - `schid_new`: New School ID (identifier, string)
  - `hea`: Village ID (identifier, string)
  - `hscid`: School ID (identifier, string)
  - `hno`: Student ID (identifier, string)
  - `hsex`: Jenis kelamin — categorical (1 = Laki-laki, 3 = Perempuan)
  - `hcdy`: Tanggal lahir — numeric (day of birth)
  - `hcmth`: Bulan lahir — numeric (month of birth)
  - `hcyr`: Tahun lahir — numeric (year of birth)
  - `hfedu`: Pendidikan Ayah — categorical (0 = Tidak sekolah, 1 = SD, 2 = SMP, 3 = SMA/SMK, 4 = D1/D2/D3, 5 = D4/S1, 6 = S2/S3, 8 = Tidak tahu, 9 = Missing)
  - `hmedu`: Pendidikan Ibu — categorical (0 = Tidak sekolah, 1 = SD, 2 = SMP, 3 = SMA/SMK, 4 = D1/D2/D3, 5 = D4/S1, 6 = S2/S3, 8 = Tidak tahu, 9 = Missing)
  - `hkelas`: Kelas (class/grade code; string, not value-labeled)
  - `hidtch`: ID guru yang mengajar (teacher ID; string)
  - `hpaud`: Pernah sekolah DI PAUD — categorical (1 = Ya, 3 = Tidak, 9 = Missing)
  - `hage`: Usia anak — numeric (age in years)

#### h_data_upd.dta
- **Description**: Survey Data: Module H (Student Information) Data (Updated)
- **Cases**: 28790
- **Variables**: 16
- **Variables**:
  - `studentid_new`: New Student ID (identifier, string)
  - `villageid_new`: New Village ID (identifier, string)
  - `schid_new`: New School ID (identifier, string)
  - `hea`: Village ID (identifier, string)
  - `hscid`: School ID (identifier, string)
  - `hno`: Student ID (identifier, string)
  - `hsex`: Jenis kelamin — categorical (1 = Laki-laki, 3 = Perempuan)
  - `hcdy`: Tanggal lahir — numeric (day of birth)
  - `hcmth`: Bulan lahir — numeric (month of birth)
  - `hcyr`: Tahun lahir — numeric (year of birth)
  - `hfedu`: Pendidikan Ayah — categorical (0 = Tidak sekolah, 1 = SD, 2 = SMP, 3 = SMA/SMK, 4 = D1/D2/D3, 5 = D4/S1, 6 = S2/S3, 8 = Tidak tahu, 9 = Missing)
  - `hmedu`: Pendidikan Ibu — categorical (0 = Tidak sekolah, 1 = SD, 2 = SMP, 3 = SMA/SMK, 4 = D1/D2/D3, 5 = D4/S1, 6 = S2/S3, 8 = Tidak tahu, 9 = Missing)
  - `hkelas`: Kelas (class/grade code; string, not value-labeled)
  - `hidtch`: ID guru yang mengajar (teacher ID; string)
  - `hpaud`: Pernah sekolah DI PAUD — categorical (1 = Ya, 3 = Tidak, 9 = Missing)
  - `hage`: Usia anak — numeric (age in years)

---

### Module J: Individual Test

#### j_cov.dta
- **Description**: Survey Data: Module J (Individual Test), Section Cover
- **Cases**: 10099
- **Variables**: 28
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `jea`: VillageID — string
  - `jscid`: SchoolID(sequence) — string
  - `jstdid`: STUDENT ID — string
  - `jcov01a`: Tanggal penilaian#tanggal — numeric
  - `jcov01b`: Tanggal penilaian#bulan — numeric
  - `jcov01c`: Tanggal penilaian#tahun — numeric
  - `jcov03a`: TeacherID — numeric
  - `jcov04b`: Kode PENILAI — string
  - `jcov06`: Kelas — numeric
  - `jcov07`: Tinggal bersama — string
  - `jcov07oth`: Tinggal bersama#others — string
  - `jcov08`: Belajar bersama — string
  - `jcov08oth`: Belajar bersama#others — string
  - `jcov09`: Bahasa yang digunakan saat belajar di rumah — string
  - `jcov09oth`: Bahasa yang digunakan saat belajar di rumah#others — string
  - `jcov10a`: Jam mulai soal bahasa — categorical (6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 19, 99.Missing)
  - `jcov10b`: Menit mulai soal bahasa — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)
  - `jcov10c`: Jam akhir soal bahasa — categorical (7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 18, 19, 99.Missing)
  - `jcov10d`: Menit akhir soal bahasa — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)
  - `jcov11a`: Jam mulai soal matematika — categorical (0, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 99.Missing)
  - `jcov11b`: Menit mulai soal matematika — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)
  - `jcov11c`: Jam akhir soal matematika — categorical (0, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 22, 99.Missing)
  - `jcov11d`: Menit akhir soal matematika — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)

#### j_cp.dta
- **Description**: Survey Data: Module J (Individual Test), Section CP
- **Cases**: 10099
- **Variables**: 23
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `jea`: VillageID — string
  - `jscid`: SchoolID(sequence) — string
  - `jstdid`: STUDENT ID — string
  - `jnote1`: Assesment note — string
  - `jnote2`: Assesment note — string
  - `jnote3`: Assesment note — string
  - `jnote4`: Assesment note — string
  - `jnote5`: Assesment note — string
  - `jnote6`: Assesment note — string
  - `jnote7`: Assesment note — string
  - `jnote8`: Assesment note — string
  - `jnote9`: Assesment note — string
  - `jnote10`: Assesment note — string
  - `jnote11`: Assesment note — string
  - `jnote12`: Assesment note — string
  - `jnote13`: Assesment note — string
  - `jnote14`: Assesment note — string
  - `jnote15`: Assesment note — string

#### j_tes1.dta
- **Description**: Survey Data: Module J (Individual Test) - Bahasa Indonesia Answer
- **Cases**: 232277
- **Variables**: 11
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `jea`: VillageID — string
  - `jscid`: SchoolID(sequence) — string
  - `jstdid`: STUDENT ID — string
  - `jt1idx`: Sequence — numeric
  - `jt1s1`: Dummy — numeric
  - `jt1s1soal`: Answer Bahasa — string

#### j_tes2.dta
- **Description**: Survey Data: Module J (Individual Test) - Mathematics Answer
- **Cases**: 302970
- **Variables**: 11
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `jea`: VillageID — string
  - `jscid`: SchoolID(sequence) — string
  - `jstdid`: STUDENT ID — string
  - `jt2idx`: Sequence — numeric
  - `jt2s2`: Dummy — numeric
  - `jt2s2soal`: Answer Matematika — string


### Module K: Group Test

#### k_cov.dta
- **Description**: Survey Data: Module K (Group Test), Section Cover
- **Cases**: 16514
- **Variables**: 30
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `kea`: VillageID — string
  - `kscid`: SchoolID(sequence) — string
  - `kstdid`: STUDENT ID — string
  - `kcov01a`: Tanggal penilaian#tanggal — numeric
  - `kcov01b`: Tanggal penilaian#Bulan — numeric
  - `kcov01c`: Tanggal penilaian#Tahun — numeric
  - `kcov03a`: TeacherID — numeric
  - `kcov04b`: Kode penilai — string
  - `kcov06`: Kelas — numeric
  - `kcov07`: Tinggal Bersama — string
  - `kcov08`: Belajar bersama — string
  - `kcov09`: Bahasa yang digunakan saat belajar di rumah — string
  - `kcov09oth`: Bahasa yang digunakan saat belajar di rumah#others — string
  - `kpaket`: Paket soal — string
  - `kcov10a`: Jam mulai soal bahasa — categorical (6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 99.Missing)
  - `kcov10b`: Menit mulai soal bahasa — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)
  - `kcov10c`: Jam akhir soal bahasa — categorical (7, 8, 9, 10, 11, 12, 13, 14, 16, 19, 23, 99.Missing)
  - `kcov10d`: Menit akhir soal bahasa — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)
  - `kcov11a`: Jam mulai soal matematika — categorical (7, 8, 9, 10, 11, 12, 13, 14, 16, 99.Missing)
  - `kcov11b`: Menit mulai soal matematika — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)
  - `kcov11c`: Jam akhir soal matematika — categorical (8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 99.Missing)
  - `kcov11d`: menit akhir soal matematika — categorical (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 99.Missing)
  - `kcov12a`: Tanggal pelaksanaan latihan tambahan — numeric
  - `kcov12b`: Bulan pelaksanaan latihan tambahan — numeric
  - `kcov12c`: Tahun pelaksanaan latihan tambahan — numeric

#### k_cp.dta
- **Description**: Survey Data: Module K (Group Test), Section CP
- **Cases**: 16514
- **Variables**: 23
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `kea`: VillageID — string
  - `kscid`: SchoolID(sequence) — string
  - `kstdid`: STUDENT ID — string
  - `knote1`: Assesment note — string
  - `knote2`: Assesment note — string
  - `knote3`: Assesment note — string
  - `knote4`: Assesment note — string
  - `knote5`: Assesment note — string
  - `knote6`: Assesment note — string
  - `knote7`: Assesment note — string
  - `knote8`: Assesment note — string
  - `knote9`: Assesment note — string
  - `knote10`: Assesment note — string
  - `knote11`: Assesment note — string
  - `knote12`: Assesment note — string
  - `knote13`: Assesment note — string
  - `knote14`: Assesment note — string
  - `knote15`: Assesment note — string

#### k_tes1.dta
- **Description**: Survey Data: Module K (Group Test) - Bahasa Indonesia Answer
- **Cases**: 379822
- **Variables**: 11
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `kea`: VillageID — string
  - `kscid`: SchoolID(sequence) — string
  - `kstdid`: STUDENT ID — string
  - `kt1idx`: Sequence — numeric
  - `kt1s1`: Dummy — numeric
  - `kt1s1soal`: Answer Bahasa — string

#### k_tes2.dta
- **Description**: Survey Data: Module K (Group Test) - Mathematics Answer
- **Cases**: 495420
- **Variables**: 11
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `kea`: VillageID — string
  - `kscid`: SchoolID(sequence) — string
  - `kstdid`: STUDENT ID — string
  - `kt2idx`: Sequence — numeric
  - `kt2s2`: dummy — numeric
  - `kt2s2soal`: Answer Matematika — string

#### k_tes3.dta
- **Description**: Survey Data: Module K (Group Test)
- **Cases**: 39144
- **Variables**: 11
- **Variables**:
  - `villageid_new`: New Village ID — string
  - `schid_new`: New School ID — string
  - `parentid_new`: New Parent ID — string
  - `studentid_new`: New Student ID #equal to childid_new — string
  - `childid_new`: New Child ID — string
  - `kea`: VillageID — string
  - `kscid`: SchoolID(sequence) — string
  - `kstdid`: STUDENT ID — string
  - `kt3idx`: Sequence — numeric
  - `kt3s3`: Dummy — numeric
  - `kt3s3soal`: Answer — string


### Additional Files

#### kk.dta
- **Description**: Survey Data: Module D Section KK
- **Cases**: 5400
- **Variables**: 21
- **Variables**: *[To be populated from data dictionary]*

#### bahasa_anchor.dta
- **Description**: Survey Data: Student Bahasa Indonesia Test Answers and Result
- **Cases**: [To be verified]
- **Variables**: [To be verified]
- **Variables**: *[To be populated from data dictionary]*

#### math_anchor.dta
- **Description**: Survey Data: Student Mathematics Test Answers and Result
- **Cases**: 26613
- **Variables**: 598
- **Variables**: *[To be populated from data dictionary]*

#### sla_qx_level.dta
- **Description**: Survey Data: Student Test Answer and Result (Bahasa Indonesia and Mathematics)
- **Cases**: 798390
- **Variables**: 45
- **Variables**: *[To be populated from data dictionary]*

---

## Summary Statistics

| Module | Number of Files | Total Cases (Approx.) | Total Variables (Approx.) |
|--------|----------------|----------------------|---------------------------|
| Module A | 17 | ~7,000 | ~250 |
| Module B | 28 | ~6,000 | ~450 |
| Module C | 23 | ~5,000 | ~380 |
| Module D | 25 | ~5,000 | ~420 |
| Module E | 33 | ~7,000 | ~550 |
| Module F | 18 | ~15,000 | ~250 |
| Module H | 3 | ~28,800 | ~38 |
| Module J | 3 | ~346,000 | ~62 |
| Module K | 4 | ~1,036,000 | ~75 |
| Additional Files | 4 | ~880,000 | ~664 |
| **Total** | **158** | **~2,330,800** | **~3,159** |

---

## How to Use This Dictionary

1. **Accessing Variable Details**: To view detailed variable descriptions for each file, visit the [World Bank Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4341/data-dictionary) and click on the specific file name.

2. **File Naming Convention**: 
   - Files are named with a module prefix (a_, b_, c_, etc.) followed by a section code
   - Section codes typically correspond to survey sections (e.g., `cov` = cover, `cp` = control panel, `ik` = section IK, etc.)
   - Some files have alternative versions marked with `_1_` suffix

3. **Updating This Document**: As you access variable details from the World Bank site, replace the `*[To be populated from data dictionary]*` placeholders with actual variable names and descriptions.

4. **Data File Format**: All files are in Stata format (.dta) and can be opened using Stata, R (with `haven` package), or Python (with `pandas.read_stata()`).

---

## References

- **World Bank Microdata Library**: https://microdata.worldbank.org/index.php/catalog/4341
- **Data Dictionary**: https://microdata.worldbank.org/index.php/catalog/4341/data-dictionary
- **DOI**: https://doi.org/10.48529/dsrx-n904

---

*Last Updated: [Date to be updated when variables are populated]*

