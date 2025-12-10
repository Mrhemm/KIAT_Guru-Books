# Data Dictionary: KIAT Guru Impact Evaluation 2016-2018 Process Monitoring

**Reference ID**: IDN_2016-2018_KIAT-GURU-PM_v01-ID_M  
**DOI**: https://doi.org/10.48529/y49e-tr27  
**Producer(s)**: Arya Gaduh, Menno Pradhan, Jan Priebe, Dewi Susanti, Social Sustainability and Inclusion (SEAS2) Unit  
**Source**: [World Bank Microdata Library - Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary)

---

## Overview

This document provides a comprehensive data dictionary for all variables in the KIAT Guru Impact Evaluation 2016-2018 Process Monitoring dataset. The process monitoring data was collected in Indonesia from 2017-2018 to track the implementation and progress of the KIAT Guru program.

**Note**: Detailed variable descriptions for each file can be accessed by clicking on individual file links in the [World Bank Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary). This document provides the file structure and metadata. Variable-level details should be added from the individual file pages.

### Abstract
The KIAT Guru program is an intervention that links a community-based monitoring scheme with a government allowance specifically received by teachers working in remote schools in Indonesia. The program was launched by the Ministry of Education and Culture (MoEC) and the National Team for the Acceleration of Poverty Reduction (TNP2K) and was developed in collaboration with the World Bank. This process monitoring dataset tracks the day-to-day implementation of the program, including teacher attendance, scorecard evaluations, school characteristics, and meeting participation.

### Unit of Analysis
Schools, Teachers, School Principals, Meetings, Daily Attendance Records, Scorecard Evaluations

### Data Collection Period
2017 - 2018

---

### Data Files

#### file_1.dta
- **Cases**: 203
- **Variables**: 20
- **Variables**:
  - `kab_id`: ID BPS Kabupaten — string
  - `kec_id`: ID BPS Kecamatan — string
  - `desa_id`: ID BPS Desa — string
  - `kelompok`: Kelompok Perlakuan — string
  - `schid_new`: ID sekolah — string
  - `comprehend`: Pemahaman guru tentang pengaitan pembayaran dengan kehadiran/layanan — categorical (1. Paham, 2. Tidak paham, 9. Missing)
  - `date_meet1`: Tanggal pemetaan sekolah — string
  - `date_meet2`: Tanggal pertemuan sosialisasi — string
  - `date_meet3`: Tanggal pertemuan anak — string
  - `date_meet4`: Tanggal pertemuan orang tua — string
  - `date_meet5`: Tanggal pertemuan guru — string
  - `date_meet6`: Tanggal pertemuan gabungan — string
  - `date_meet7`: Tanggal pertemuan SPL dan KPL — string
  - `month_firstpayment`: Bulan pembayaran mulai berdasarkan penilaian — numeric
  - `month_firstscoring`: Bulan penilaian dimulai — numeric
  - `month_lastfmfacil`: Bulan terakhir FM memfasilitasi PRB hingga Maret 2018 — numeric
  - `month_firstcadrefacil`: Bulan pertama kader memfasilitasi PRB — numeric
  - `month_lastcadrefacil`: Bulan terakhir kader memfasilitasi PRB hingga Maret 2018 — numeric
  - `facil_cadre`: Jumlah fasilitasi pertemuan bulanan oleh kader KIAT Guru hingga Maret 2018 — numeric
  - `facil_fm`: Jumlah fasilitasi pertemuan bulanan oleh kader FM hingga Maret 2018 — numeric

#### file_2_dhg.dta
- **Cases**: 4343
- **Variables**: 49
- **Variables**:
  - `kab_id`: ID BPS Kabupaten — string
  - `kec_id`: ID BPS Kecamatan — string
  - `desa_id`: ID BPS Desa — string
  - `bulan`: Bulan observasi penilaian — string
  - `identif_month`: Periode data DHG — categorical (Sebelum KIAT Guru, PRB Pertama, Oktober 2017, Bulan pelaksanaan SKG, Maret 2018)
  - `jhb`: Jumlah hari dalam bulan — numeric
  - `jhk`: Jumlah hari kerja dalam 1 bulan — numeric
  - `jhm`: Jumlah hari guru masuk dalam 1 bulan — numeric
  - `jhtm`: Jumlah hari guru tidak masuk dalam 1 bulan — numeric
  - `s`: Jumlah hari guru sakit dalam 1 bulan — numeric
  - `d`: Jumlah hari guru dinas dalam 1 bulan — numeric
  - `i`: Jumlah hari guru izin dalam 1 bulan — numeric
  - `a`: Jumlah hari guru absen tanpa keterangan dalam 1 bulan — numeric
  - `ln`: Jumlah hari libur nasional pada bulan terkait — numeric
  - `lb`: Jumlah hari libur kabupaten pada bulan terkait — numeric
  - `lk`: Jumlah hari libur spesifik sekolah pada bulan terkait — numeric
  - `t`: Jumlah hari sekolah tutup pada bulan terkait — numeric
  - `missing_data`: Jumlah hari yang kategori izinnya tidak bisa teridentifikasi karena alasan tekni — numeric
  - `date1`: Tanggal 1 — string
  - `date2`: Tanggal 2 — string
  - `date3`: Tanggal 3 — string
  - `date4`: Tanggal 4 — string
  - `date5`: Tanggal 5 — string
  - `date6`: Tanggal 6 — string
  - `date7`: Tanggal 7 — string
  - `date8`: Tanggal 8 — string
  - `date9`: Tanggal 9 — string
  - `date10`: Tanggal 10 — string
  - `date11`: Tanggal 11 — string
  - `date12`: Tanggal 12 — string
  - `date13`: Tanggal 13 — string
  - `date14`: Tanggal 14 — string
  - `date15`: Tanggal 15 — string
  - `date16`: Tanggal 16 — string
  - `date17`: Tanggal 17 — string
  - `date18`: Tanggal 18 — string
  - `date19`: Tanggal 19 — string
  - `date20`: Tanggal 20 — string
  - `date21`: Tanggal 21 — string
  - `date22`: Tanggal 22 — string
  - `date23`: Tanggal 23 — string
  - `date24`: Tanggal 24 — string
  - `date25`: Tanggal 25 — string
  - `date26`: Tanggal 26 — string
  - `date27`: Tanggal 27 — string
  - `date28`: Tanggal 28 — string
  - `date29`: Tanggal 29 — string
  - `date30`: Tanggal 30 — string
  - `date31`: Tanggal 31 — string

#### file_2_flg.dta
- **Cases**: 2470
- **Variables**: 57
- **Variables**:
  - `prov_id`: ID BPS Provinsi — string
  - `kab_id`: ID BPS Kabupaten — string
  - `kec_id`: ID BPS Kecamatan — string
  - `desa_id`: Desa — string
  - `kelompok`: Kelompok Perlakuan — string
  - `jenis_flg`: Jenis FLG — string
  - `jenis_flg_con`: Jenis FLG umum — string
  - `indikator`: Indikator FLG yang terkait dengan kehadiran — string
  - `nomorindikator`: Nomor Urut Indikator di FLG — numeric
  - `bobotmax1`: Bobot indikator FLG terkait kehadiran — numeric
  - `periode`: Periode ditetapkannya FLG — categorical (Pertama kali FLG dibentuk, FLG yang digunakan pada penilaian pertama, FLG amandemen)
  - `mon_arr`: Ekspektasi jam datang guru hari Senin — string
  - `mon_dep`: Ekspektasi jam pulang guru hari Senin — string
  - `mon_total`: Ekspektasi total jam kerja guru di hari Senin — string
  - `tue_arr`: Ekspektasi jam datang guru hari Selasa — string
  - `tue_dep`: Ekspektasi jam pulang guru hari Selasa — string
  - `tue_total`: Ekspektasi total jam kerja guru di hari Selasa — string
  - `wed_arr`: Ekspektasi jam datang guru hari Rabu — string
  - `wed_dep`: Ekspektasi jam pulang guru hari Rabu — string
  - `wed_total`: Ekspektasi total jam kerja guru di hari Rabu — string
  - `thu_arr`: Ekspektasi jam datang guru hari Kamis — string
  - `thu_dep`: Ekspektasi jam pulang guru hari Kamis — string
  - `thu_total`: Ekspektasi total jam kerja guru di hari Kamis — string
  - `fri_arr`: Ekspektasi jam datang guru hari Jumat — string
  - `fri_dep`: Ekspektasi jam pulang guru hari Jumat — string
  - `fri_total`: Ekspektasi total jam kerja guru di hari Jumat — string
  - `sat_arr`: Ekspektasi jam datang guru hari Sabtu — string
  - `sat_dep`: Ekspektasi jam pulang guru hari Sabtu — string
  - `sat_total`: Ekspektasi total jam kerja guru di hari Sabtu — string
  - `minmax_a`: Kode minimum/maksimum jumlah hari guru diekspektasi hadir tepat waktu untuk mend — string
  - `total_a`: Jumlah hari guru harus hadir di sekolah tepat waktu agar bisa mencapai nilai mak — string
  - `measure_a`: Unit pengukuran total_a — string
  - `period_a`: Periode penilaian sub-indikator a — string
  - `maxscore_a`: Nilai maksimal sub-indikator a — numeric
  - `minmax_b`: Kode minimum/maksimum jumlah hari guru diperbolehkan hadir terlambat/pulang cepa — string
  - `total_b`: Jumlah hari guru diperbolehkan hadir terlambat/pulang cepat tetapi masih bisa me — string
  - `measure_b`: Unit pengukuran total_b — string
  - `period_b`: Periode penilaian sub-indikator b — string
  - `maxscore_b`: Nilai maksimal sub-indikator b — numeric
  - `minmax_c`: Kode minimum/maksimum jumlah hari guru diperbolehkan tidak hadir dengan surat te — string
  - `total_c`: Jumlah hari guru diperbolehkan tidak hadir dengan surat tetapi masih mendapat ni — string
  - `measure_c`: Unit pengukuran total_c — string
  - `period_c`: Periode penilaian sub-indikator c — string
  - `maxscore_c`: Nilai maksimal sub-indikator c — string
  - `minmax_d`: Kode minimum/maksimum jumlah hari guru diperbolehkan tidak hadir tanpa surat tet — string
  - `total_d`: Jumlah hari guru diperbolehkan tidak hadir tanpa surat tetapi masih mendapat nil — string
  - `measure_d`: Unit pengukuran total_d — string
  - `period_d`: Periode penilaian sub-indikator d — string
  - `maxscore_d`: Nilai maksimal sub-indikator d — numeric
  - `other_1`: Indikator kehadiran lainnya — string
  - `other_2`: Indikator kehadiran lainnya — string
  - `other_3`: Indikator kehadiran lainnya — string
  - `other_4`: Indikator kehadiran lainnya — string
  - `other_5`: Indikator kehadiran lainnya — string
  - `other_6`: Indikator kehadiran lainnya — string
  - `other_7`: Indikator kehadiran lainnya — string
  - `other_8`: Indikator kehadiran lainnya — string

#### file_2_fpkg.dta
- **Cases**: 6917
- **Variables**: 194
- **Variables**:
  - `id`: Observation ID — string
  - `kab_id`: ID BPS Kabupaten — numeric
  - `kec_id`: ID BPS Kecamatan — string
  - `desa_id`: ID BPS Desa — string
  - `bentuk_form`: Tipe FPKG yang digunakan untuk menilai guru — string
  - `ada_penilaian`: Apakah terdapat penilaian FPKG pada bulan terkait — string
  - `bulan`: Bulan observasi penilaian — string
  - `id_guru`: ID Guru pada data monitoring — string
  - `JK_rev_1`: Jumlah jam kerja guru yang terjadwal pada tanggal 1 — string
  - `A_rev_1`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 1 — string
  - `B_rev_1`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 1 — string
  - `tambahan_rev_1`: Informasi tambahan dari guru pada tanggal 1 — string
  - `C_rev_1`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 1 — string
  - `kesimpulan_rev_1`: Kode kesimpulan kehadiran guru pada tanggal 1 — string
  - `JK_rev_2`: Jumlah jam kerja guru yang terjadwal pada tanggal 2 — string
  - `A_rev_2`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 2 — string
  - `B_rev_2`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 2 — string
  - `tambahan_rev_2`: Informasi tambahan dari guru pada tanggal 2 — string
  - `C_rev_2`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 2 — string
  - `kesimpulan_rev_2`: Kode kesimpulan kehadiran guru pada tanggal 2 — string
  - `JK_rev_3`: Jumlah jam kerja guru yang terjadwal pada tanggal 3 — string
  - `A_rev_3`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 3 — string
  - `B_rev_3`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 3 — string
  - `tambahan_rev_3`: Informasi tambahan dari guru pada tanggal 3 — string
  - `C_rev_3`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 3 — string
  - `kesimpulan_rev_3`: Kode kesimpulan kehadiran guru pada tanggal 3 — string
  - `JK_rev_4`: Jumlah jam kerja guru yang terjadwal pada tanggal 4 — string
  - `A_rev_4`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 4 — string
  - `B_rev_4`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 4 — string
  - `tambahan_rev_4`: Informasi tambahan dari guru pada tanggal 4 — string
  - `C_rev_4`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 4 — string
  - `kesimpulan_rev_4`: Kode kesimpulan kehadiran guru pada tanggal 4 — string
  - `JK_rev_5`: Jumlah jam kerja guru yang terjadwal pada tanggal 5 — string
  - `A_rev_5`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 5 — string
  - `B_rev_5`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 5 — string
  - `tambahan_rev_5`: Informasi tambahan dari guru pada tanggal 5 — string
  - `C_rev_5`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 5 — string
  - `kesimpulan_rev_5`: Kode kesimpulan kehadiran guru pada tanggal 5 — string
  - `JK_rev_6`: Jumlah jam kerja guru yang terjadwal pada tanggal 6 — string
  - `A_rev_6`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 6 — string
  - `B_rev_6`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 6 — string
  - `tambahan_rev_6`: Informasi tambahan dari guru pada tanggal 6 — string
  - `C_rev_6`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 6 — string
  - `kesimpulan_rev_6`: Kode kesimpulan kehadiran guru pada tanggal 6 — string
  - `JK_rev_7`: Jumlah jam kerja guru yang terjadwal pada tanggal 7 — string
  - `A_rev_7`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 7 — string
  - `B_rev_7`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 7 — string
  - `tambahan_rev_7`: Informasi tambahan dari guru pada tanggal 7 — string
  - `C_rev_7`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 7 — string
  - `kesimpulan_rev_7`: Kode kesimpulan kehadiran guru pada tanggal 7 — string
  - `JK_rev_8`: Jumlah jam kerja guru yang terjadwal pada tanggal 8 — string
  - `A_rev_8`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 8 — string
  - `B_rev_8`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 8 — string
  - `tambahan_rev_8`: Informasi tambahan dari guru pada tanggal 8 — string
  - `C_rev_8`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 8 — string
  - `kesimpulan_rev_8`: Kode kesimpulan kehadiran guru pada tanggal 8 — string
  - `JK_rev_9`: Jumlah jam kerja guru yang terjadwal pada tanggal 9 — string
  - `A_rev_9`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 9 — string
  - `B_rev_9`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 9 — string
  - `tambahan_rev_9`: Informasi tambahan dari guru pada tanggal 9 — string
  - `C_rev_9`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 9 — string
  - `kesimpulan_rev_9`: Kode kesimpulan kehadiran guru pada tanggal 9 — string
  - `JK_rev_10`: Jumlah jam kerja guru yang terjadwal pada tanggal 10 — string
  - `A_rev_10`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 10 — string
  - `B_rev_10`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 10 — string
  - `tambahan_rev_10`: Informasi tambahan dari guru pada tanggal 10 — string
  - `C_rev_10`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 10 — string
  - `kesimpulan_rev_10`: Kode kesimpulan kehadiran guru pada tanggal 10 — string
  - `JK_rev_11`: Jumlah jam kerja guru yang terjadwal pada tanggal 11 — string
  - `A_rev_11`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 11 — string
  - `B_rev_11`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 11 — string
  - `tambahan_rev_11`: Informasi tambahan dari guru pada tanggal 11 — string
  - `C_rev_11`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 11 — string
  - `kesimpulan_rev_11`: Kode kesimpulan kehadiran guru pada tanggal 11 — string
  - `JK_rev_12`: Jumlah jam kerja guru yang terjadwal pada tanggal 12 — string
  - `A_rev_12`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 12 — string
  - `B_rev_12`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 12 — string
  - `tambahan_rev_12`: Informasi tambahan dari guru pada tanggal 12 — string
  - `C_rev_12`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 12 — string
  - `kesimpulan_rev_12`: Kode kesimpulan kehadiran guru pada tanggal 12 — string
  - `JK_rev_13`: Jumlah jam kerja guru yang terjadwal pada tanggal 13 — string
  - `A_rev_13`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 13 — string
  - `B_rev_13`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 13 — string
  - `tambahan_rev_13`: Informasi tambahan dari guru pada tanggal 13 — string
  - `C_rev_13`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 13 — string
  - `kesimpulan_rev_13`: Kode kesimpulan kehadiran guru pada tanggal 13 — string
  - `JK_rev_14`: Jumlah jam kerja guru yang terjadwal pada tanggal 14 — string
  - `A_rev_14`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 14 — string
  - `B_rev_14`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 14 — string
  - `tambahan_rev_14`: Informasi tambahan dari guru pada tanggal 14 — string
  - `C_rev_14`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 14 — string
  - `kesimpulan_rev_14`: Kode kesimpulan kehadiran guru pada tanggal 14 — string
  - `JK_rev_15`: Jumlah jam kerja guru yang terjadwal pada tanggal 15 — string
  - `A_rev_15`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 15 — string
  - `B_rev_15`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 15 — string
  - `tambahan_rev_15`: Informasi tambahan dari guru pada tanggal 15 — string
  - `C_rev_15`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 15 — string
  - `kesimpulan_rev_15`: Kode kesimpulan kehadiran guru pada tanggal 15 — string
  - `JK_rev_16`: Jumlah jam kerja guru yang terjadwal pada tanggal 16 — string
  - `A_rev_16`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 16 — string
  - `B_rev_16`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 16 — string
  - `tambahan_rev_16`: Informasi tambahan dari guru pada tanggal 16 — string
  - `C_rev_16`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 16 — string
  - `kesimpulan_rev_16`: Kode kesimpulan kehadiran guru pada tanggal 16 — string
  - `JK_rev_17`: Jumlah jam kerja guru yang terjadwal pada tanggal 17 — string
  - `A_rev_17`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 17 — string
  - `B_rev_17`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 17 — string
  - `tambahan_rev_17`: Informasi tambahan dari guru pada tanggal 17 — string
  - `C_rev_17`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 17 — string
  - `kesimpulan_rev_17`: Kode kesimpulan kehadiran guru pada tanggal 17 — string
  - `JK_rev_18`: Jumlah jam kerja guru yang terjadwal pada tanggal 18 — string
  - `A_rev_18`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 18 — string
  - `B_rev_18`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 18 — string
  - `tambahan_rev_18`: Informasi tambahan dari guru pada tanggal 18 — string
  - `C_rev_18`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 18 — string
  - `kesimpulan_rev_18`: Kode kesimpulan kehadiran guru pada tanggal 18 — string
  - `JK_rev_19`: Jumlah jam kerja guru yang terjadwal pada tanggal 19 — string
  - `A_rev_19`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 19 — string
  - `B_rev_19`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 19 — string
  - `tambahan_rev_19`: Informasi tambahan dari guru pada tanggal 19 — string
  - `C_rev_19`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 19 — string
  - `kesimpulan_rev_19`: Kode kesimpulan kehadiran guru pada tanggal 19 — string
  - `JK_rev_20`: Jumlah jam kerja guru yang terjadwal pada tanggal 20 — string
  - `A_rev_20`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 20 — string
  - `B_rev_20`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 20 — string
  - `tambahan_rev_20`: Informasi tambahan dari guru pada tanggal 20 — string
  - `C_rev_20`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 20 — string
  - `kesimpulan_rev_20`: Kode kesimpulan kehadiran guru pada tanggal 20 — string
  - `JK_rev_21`: Jumlah jam kerja guru yang terjadwal pada tanggal 21 — string
  - `A_rev_21`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 21 — string
  - `B_rev_21`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 21 — string
  - `tambahan_rev_21`: Informasi tambahan dari guru pada tanggal 21 — string
  - `C_rev_21`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 21 — string
  - `kesimpulan_rev_21`: Kode kesimpulan kehadiran guru pada tanggal 21 — string
  - `JK_rev_22`: Jumlah jam kerja guru yang terjadwal pada tanggal 22 — string
  - `A_rev_22`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 22 — string
  - `B_rev_22`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 22 — string
  - `tambahan_rev_22`: Informasi tambahan dari guru pada tanggal 22 — string
  - `C_rev_22`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 22 — string
  - `kesimpulan_rev_22`: Kode kesimpulan kehadiran guru pada tanggal 22 — string
  - `JK_rev_23`: Jumlah jam kerja guru yang terjadwal pada tanggal 23 — string
  - `A_rev_23`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 23 — string
  - `B_rev_23`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 23 — string
  - `tambahan_rev_23`: Informasi tambahan dari guru pada tanggal 23 — string
  - `C_rev_23`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 23 — string
  - `kesimpulan_rev_23`: Kode kesimpulan kehadiran guru pada tanggal 23 — string
  - `JK_rev_24`: Jumlah jam kerja guru yang terjadwal pada tanggal 24 — string
  - `A_rev_24`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 24 — string
  - `B_rev_24`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 24 — string
  - `tambahan_rev_24`: Informasi tambahan dari guru pada tanggal 24 — string
  - `C_rev_24`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 24 — string
  - `kesimpulan_rev_24`: Kode kesimpulan kehadiran guru pada tanggal 24 — string
  - `JK_rev_25`: Jumlah jam kerja guru yang terjadwal pada tanggal 25 — string
  - `A_rev_25`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 25 — string
  - `B_rev_25`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 25 — string
  - `tambahan_rev_25`: Informasi tambahan dari guru pada tanggal 25 — string
  - `C_rev_25`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 25 — string
  - `kesimpulan_rev_25`: Kode kesimpulan kehadiran guru pada tanggal 25 — string
  - `JK_rev_26`: Jumlah jam kerja guru yang terjadwal pada tanggal 26 — string
  - `A_rev_26`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 26 — string
  - `B_rev_26`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 26 — string
  - `tambahan_rev_26`: Informasi tambahan dari guru pada tanggal 26 — string
  - `C_rev_26`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 26 — string
  - `kesimpulan_rev_26`: Kode kesimpulan kehadiran guru pada tanggal 26 — string
  - `JK_rev_27`: Jumlah jam kerja guru yang terjadwal pada tanggal 27 — string
  - `A_rev_27`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 27 — string
  - `B_rev_27`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 27 — string
  - `tambahan_rev_27`: Informasi tambahan dari guru pada tanggal 27 — string
  - `C_rev_27`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 27 — string
  - `kesimpulan_rev_27`: Kode kesimpulan kehadiran guru pada tanggal 27 — string
  - `JK_rev_28`: Jumlah jam kerja guru yang terjadwal pada tanggal 28 — string
  - `A_rev_28`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 28 — string
  - `B_rev_28`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 28 — string
  - `tambahan_rev_28`: Informasi tambahan dari guru pada tanggal 28 — string
  - `C_rev_28`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 28 — string
  - `kesimpulan_rev_28`: Kode kesimpulan kehadiran guru pada tanggal 28 — string
  - `JK_rev_29`: Jumlah jam kerja guru yang terjadwal pada tanggal 29 — string
  - `A_rev_29`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 29 — string
  - `B_rev_29`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 29 — string
  - `tambahan_rev_29`: Informasi tambahan dari guru pada tanggal 29 — string
  - `C_rev_29`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 29 — string
  - `kesimpulan_rev_29`: Kode kesimpulan kehadiran guru pada tanggal 29 — string
  - `JK_rev_30`: Jumlah jam kerja guru yang terjadwal pada tanggal 30 — string
  - `A_rev_30`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 30 — string
  - `B_rev_30`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 30 — string
  - `tambahan_rev_30`: Informasi tambahan dari guru pada tanggal 30 — string
  - `C_rev_30`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 30 — string
  - `kesimpulan_rev_30`: Kode kesimpulan kehadiran guru pada tanggal 30 — string
  - `JK_rev_31`: Jumlah jam kerja guru yang terjadwal pada tanggal 31 — string
  - `A_rev_31`: Jumlah jam kerja guru berdasarkan DHG pada tanggal 31 — string
  - `B_rev_31`: Jumlah jam kerja guru berdasarkan KIAT Kamera pada tanggal 31 — string
  - `tambahan_rev_31`: Informasi tambahan dari guru pada tanggal 31 — string
  - `C_rev_31`: Jumlah Jumlah jam kerja guru berdasarkan kesepakatan dengan KPL pada tanggal 31 — string
  - `kesimpulan_rev_31`: Kode kesimpulan kehadiran guru pada tanggal 31 — string

#### file_2_kiat_kamera.dta
- **Cases**: 190495
- **Variables**: 12
- **Variables**:
  - `id`: ID observasi — string
  - `kab_id`: ID BPS Kabupaten — numeric
  - `kec_id`: ID BPS Kecamatan — string
  - `desa_id`: ID BPS Desa — string
  - `id_guru`: ID Guru pada data monitoring — string
  - `id_teacher_date`: ID Observasi (ID, Guru, Tanggal) — string
  - `date`: Tanggal observasi — numeric
  - `bulan`: Bulan observasi — string
  - `tf_`: Status data — categorical (Incomplete arrival time/departure time data, Complete data, Arrival time = departure time, No data, DROP, No Teacher/KIAT Kamera error)
  - `datang`: Waktu kedatangan guru — string
  - `pulang`: Waktu kepulangan guru — string
  - `total`: Total jam kerja guru — numeric

#### file_3_guruawal.dta
- **Cases**: 2542
- **Variables**: 29
- **Variables**:
  - `status`: Status Sekolah — string
  - `kelompok`: Kelompok Perlakuan — string
  - `jenisflg`: Jenis FLG — categorical (Guru Kelas, Guru Mata Pelajaran)
  - `tipeflg`: Tipe FLG — categorical (Guru Kelas, Guru Mata Pelajaran, Guru Kelas 1, Guru Kelas 2, Guru Kelas 3, Guru Kelas 4, Guru Kelas 5, Guru Kelas 6, Guru Pendidikan Agama, Guru Penjas dan Olahraga, Guru Mulok, Guru Bahasa Inggris)
  - `urutan`: Urutan indikator pada FLG — numeric
  - `id_sd_flg_ind`: ID FLG (1, NPSN, tipe FLG, Urutan) — string
  - `indikator`: Indikator FLG — string
  - `kategori`: Kesimpulan kategori FLG (a_01 - i_20) — string
  - `a_01`: Guru menggunakan berbagai teknik untuk mengajar dengan menyenangkan dan memotiva — categorical (Tidak, Ya)
  - `b_02`: Guru merancang dan melaksanakan rencana pembelajaran, dan mendampingi peserta di — categorical (Tidak, Ya)
  - `c_03`: Guru menggunakan alat bantu mengajar. — categorical (Tidak, Ya)
  - `c_04`: Guru berupaya meningkatkan kemampuan membaca, menulis, dan berhitung (calistung) — categorical (Tidak, Ya)
  - `d_05`: Guru melakukan berbagai upaya untuk meningkatkan pemahaman belajar murid, dan me — categorical (Tidak, Ya)
  - `e_06`: Guru mendisiplinkan peserta didik secara positif, tidak menggunakan kekerasan se — categorical (Tidak, Ya)
  - `e_07`: Guru memberikan motivasi, penghargaan, apresiasi, dan pujian kepada peserta didi — categorical (Tidak, Ya)
  - `e_08`: Guru menanamkan norma-norma agama, budaya, dan sosial kepada peserta didik — categorical (Tidak, Ya)
  - `e_09`: Guru menanamkan rasa kebangsaan, budaya, tertib berpakaian dan kerapian peserta — categorical (Tidak, Ya)
  - `e_10`: Guru tidak menyuruh peserta didik bekerja untuk kepentingan pribadi guru — categorical (Tidak, Ya)
  - `f_11`: Guru mengawali dan mengakhiri pembelajaran dengan tepat waktu. — categorical (Tidak, Ya)
  - `f_12`: Guru meminta ijin dan memberikan alasan dan bukti yang sah jika tidak hadir. — categorical (Tidak, Ya)
  - `f_13`: Guru yang tidak masuk digantikan guru piket atau guru pengganti, dan menjalankan — categorical (Tidak, Ya)
  - `g_14`: Guru menjadi teladan dalam pembawaan, sikap dan perilakunya di sekolah — categorical (Tidak, Ya)
  - `h_15`: Guru menggunakan dan mempromosikan penggunaan Bahasa Indonesia dalam berkomunika — categorical (Tidak, Ya)
  - `h_16`: Guru mengkomunikasikan perkembangan peserta didik kepada orang tua — categorical (Tidak, Ya)
  - `h_17`: Guru mengadakan/ menghadiri pertemuan dengan orang tua/ masyarakat dan berkomuni — categorical (Tidak, Ya)
  - `i_18`: Guru memberikan pelajaran/ jam/ bimbingan tambahan untuk meningkatkan pemahaman — categorical (Tidak, Ya)
  - `i_19`: Guru mendampingi peserta didik selama olah raga/ mulok/ pramuka/ kegiatan ekstra — categorical (Tidak, Ya)
  - `i_20`: Guru membimbing peserta didik untuk menciptakan lingkungan yang bersih dan terta — categorical (Tidak, Ya)
  - `bobot`: Bobot indikator FLG (dari total 100) — numeric

#### file_3_gururev.dta
- **Cases**: 10508
- **Variables**: 28
- **Variables**:
  - `kelompok`: Kelompok Perlakuan — string
  - `jenisflg`: Jenis FLG — categorical (Guru Kelas, Guru Mata Pelajaran)
  - `tipeflg`: Tipe FLG — categorical (Guru Mata Pelajaran, Guru Kelas 1, Guru Kelas 2, Guru Kelas 3, Guru Kelas 4, Guru Kelas 5, Guru Kelas 6, Guru Pendidikan Agama, Guru Bahasa Indonesia, Guru Matematik, Guru Pengetahuan Umum (IPA/IPS), Guru Penjas dan Olahraga, Guru PPKN, Guru Mulok, Guru Bahasa Inggris, Guru SBK (Seni Budaya dan Keterampilan), Guru Kelas 2B, Guru Kelas Jauh A, Guru Kelas Jauh B, Guru Kelas Jauh C)
  - `urutan`: Urutan indikator pada FLG — numeric
  - `indikator`: Indikator FLG — string
  - `kategori`: Kesimpulan kategori FLG (a_01 - i_20) — string
  - `bobot`: Bobot indikator FLG (dari total 100) — numeric
  - `id_guru_kn`: ID Guru pada KIAT Nilai — string
  - `a_01`: Guru menggunakan berbagai teknik untuk mengajar dengan menyenangkan dan memotiva — categorical (Tidak, Ya)
  - `b_02`: Guru merancang dan melaksanakan rencana pembelajaran, dan mendampingi peserta di — categorical (Tidak, Ya)
  - `c_03`: Guru menggunakan alat bantu mengajar. — categorical (Tidak, Ya)
  - `c_04`: Guru berupaya meningkatkan kemampuan membaca, menulis, dan berhitung (calistung) — categorical (Tidak, Ya)
  - `d_05`: Guru melakukan berbagai upaya untuk meningkatkan pemahaman belajar murid, dan me — categorical (Tidak, Ya)
  - `e_06`: Guru mendisiplinkan peserta didik secara positif, tidak menggunakan kekerasan se — categorical (Tidak, Ya)
  - `e_07`: Guru memberikan motivasi, penghargaan, apresiasi, dan pujian kepada peserta didi — categorical (Tidak, Ya)
  - `e_08`: Guru menanamkan norma-norma agama, budaya, dan sosial kepada peserta didik — categorical (Tidak, Ya)
  - `e_09`: Guru menanamkan rasa kebangsaan, budaya, tertib berpakaian dan kerapian peserta — categorical (Tidak, Ya)
  - `e_10`: Guru tidak menyuruh peserta didik bekerja untuk kepentingan pribadi guru — categorical (Tidak, Ya)
  - `f_11`: Guru mengawali dan mengakhiri pembelajaran dengan tepat waktu. — categorical (Tidak, Ya)
  - `f_12`: Guru meminta ijin dan memberikan alasan dan bukti yang sah jika tidak hadir. — categorical (Tidak, Ya)
  - `f_13`: Guru yang tidak masuk digantikan guru piket atau guru pengganti, dan menjalankan — categorical (Tidak, Ya)
  - `g_14`: Guru menjadi teladan dalam pembawaan, sikap dan perilakunya di sekolah — categorical (Tidak, Ya)
  - `h_15`: Guru menggunakan dan mempromosikan penggunaan Bahasa Indonesia dalam berkomunika — categorical (Tidak, Ya)
  - `h_16`: Guru mengkomunikasikan perkembangan peserta didik kepada orang tua — categorical (Tidak, Ya)
  - `h_17`: Guru mengadakan/ menghadiri pertemuan dengan orang tua/ masyarakat dan berkomuni — categorical (Tidak, Ya)
  - `i_18`: Guru memberikan pelajaran/ jam/ bimbingan tambahan untuk meningkatkan pemahaman — categorical (Tidak, Ya)
  - `i_19`: Guru mendampingi peserta didik selama olah raga/ mulok/ pramuka/ kegiatan ekstra — categorical (Tidak, Ya)
  - `i_20`: Guru membimbing peserta didik untuk menciptakan lingkungan yang bersih dan terta — categorical (Tidak, Ya)

#### file_3_kepsekawal.dta
- **Cases**: 1211
- **Variables**: 21
- **Variables**:
  - `status`: Status Sekolah — string
  - `kelompok`: Kelompok Perlakuan — string
  - `jenisflg`: Jenis FLG — categorical (Kepala Sekolah)
  - `urutan`: Urutan indikator pada FLG — numeric
  - `indikator`: Indikator FLG — string
  - `kategori`: Kesimpulan kategori FLG (a_01 - e_13) — string
  - `a_01`: KS menjadi teladan dalam kehadiran, pembawaan, sikap dan perilakunya di sekolah — categorical (Tidak, Ya)
  - `a_02`: KS mendisiplinkan peserta didik secara positif — categorical (Tidak, Ya)
  - `a_03`: KS memberikan motivasi, penghargaan, apresiasi, dan pujian kepada peserta didik — categorical (Tidak, Ya)
  - `a_04`: KS tanggap dan peduli terhadap  kepentingan orang atau kelompok lain, mengadakan — categorical (Tidak, Ya)
  - `b_05`: KS mengembangkan kurikulum, merancang/ melaksanakan/ memastikan guru membuat ren — categorical (Tidak, Ya)
  - `b_06`: KS mengkomunikasikan/ memastikan guru mengkomunikasikan perkembangan peserta did — categorical (Tidak, Ya)
  - `b_07`: KS menanamkan rasa kebangsaan, budaya, tertib berpakaian dan kerapian — categorical (Tidak, Ya)
  - `c_08`: KS membuat, menyampaikan, dan melaporkan rencana sekolah dan anggaran sekolah — categorical (Tidak, Ya)
  - `d_09`: KS mengelola dan  mendayagunakan sarana dan prasarana  sekolah/ madrasah secara — categorical (Tidak, Ya)
  - `d_10`: KS mengelola lingkungan sekolah  yang menjamin keamanan, keselamatan, dan  keseh — categorical (Tidak, Ya)
  - `d_11`: KS mengelola jadwal dan mensupervisi pelaksanaan kegiatan ektrakurikuler dan tug — categorical (Tidak, Ya)
  - `d_12`: KS mengelola ketatausahaan/ administrasi  sekolah/ madrasah dalam  mendukung  pe — categorical (Tidak, Ya)
  - `d_14`: KS melakukan pertemuan/rapat rutin dengan guru. — categorical (Tidak, Ya)
  - `e_13`: KS membuat jadwal mengajar, melakukan supervisi disiplin guru dan memastikan keg — categorical (Tidak, Ya)
  - `bobot`: Bobot indikator FLG (dari total 100) — categorical (3, 5, 10, 13, 15, 16, 20, 25, 30, 35, 40, 45, 50, 60)

#### file_3_kepsekrev.dta
- **Cases**: 1240
- **Variables**: 21
- **Variables**:
  - `kelompok`: Kelompok Perlakuan — string
  - `jenisflg`: Jenis FLG — categorical (1)
  - `urutan`: Urutan indikator pada FLG — numeric
  - `id_sd_flg_ind`: ID FLG (1, NPSN, tipe FLG, Urutan) — string
  - `indikator`: Indikator FLG — string
  - `kategori`: Kesimpulan kategori FLG (a_01 - e_13) — string
  - `bobot`: Bobot indikator FLG (dari total 100) — numeric
  - `a_01`: KS menjadi teladan dalam kehadiran, pembawaan, sikap dan perilakunya di sekolah — categorical (Tidak, Ya)
  - `a_02`: KS mendisiplinkan peserta didik secara positif — categorical (Tidak, Ya)
  - `a_03`: KS memberikan motivasi, penghargaan, apresiasi, dan pujian kepada peserta didik — categorical (Tidak, Ya)
  - `a_04`: KS tanggap dan peduli terhadap  kepentingan orang atau kelompok lain, mengadakan — categorical (Tidak, Ya)
  - `b_05`: KS mengembangkan kurikulum, merancang/ melaksanakan/ memastikan guru membuat ren — categorical (Tidak, Ya)
  - `b_06`: KS mengkomunikasikan/ memastikan guru mengkomunikasikan perkembangan peserta did — categorical (Tidak, Ya)
  - `b_07`: KS menanamkan rasa kebangsaan, budaya, tertib berpakaian dan kerapian — categorical (Tidak, Ya)
  - `c_08`: KS membuat, menyampaikan, dan melaporkan rencana sekolah dan anggaran sekolah — categorical (Tidak, Ya)
  - `d_09`: KS mengelola dan  mendayagunakan sarana dan prasarana  sekolah/ madrasah secara — categorical (Tidak, Ya)
  - `d_10`: KS mengelola lingkungan sekolah  yang menjamin keamanan, keselamatan, dan  keseh — categorical (Tidak, Ya)
  - `d_11`: KS mengelola jadwal dan mensupervisi pelaksanaan kegiatan ektrakurikuler dan tug — categorical (Tidak, Ya)
  - `d_12`: KS mengelola ketatausahaan/ administrasi  sekolah/ madrasah dalam  mendukung  pe — categorical (Tidak, Ya)
  - `d_14`: KS melakukan pertemuan/rapat rutin dengan guru. — categorical (Tidak, Ya)
  - `e_13`: KS membuat jadwal mengajar, melakukan supervisi disiplin guru dan memastikan keg — categorical (Tidak, Ya)

#### file_3_nilaiflg.dta
- **Cases**: 44488
- **Variables**: 15
- **Variables**:
  - `idprov`: Kode Provinsi — string
  - `idkab`: Kode Kabupaten — string
  - `iduptd`: Kode UPTD — string
  - `idkec`: Kode Kecamatan — string
  - `iddesa`: Kode Desa — string
  - `status`: Jenis Sekolah — string
  - `kelompok`: Kelompok Intervensi — string
  - `bulan`: Bulan Penilaian — string
  - `idguru`: Kode Guru — string
  - `jenisflg`: Jenis FLG yang digunakan untuk menilai guru — string
  - `flg1`: Nilai FLG Indikator 1 (Kehadiran) — numeric
  - `indicator1_weight`: Bobot FLG Indikator 1 (Kehadiran) — numeric
  - `cflg01`: Nilai persentase indikator 1 (Kehadiran) (flg1/indicator1_weight) — numeric
  - `flgtot`: Nilai persentase FLG keseluruhan — numeric
  - `exc1`: Nilai persentase FLG tanpa Indikator 1 — numeric

#### file_6_2016.dta
- **Cases**: 1973
- **Variables**: 13
- **Variables**:
  - `kab_code`: ID BPS Kabupaten — string
  - `kec_code`: ID BPS Kecamatan — string
  - `desa_code`: ID BPS Desa — string
  - `idm_2014`: Status desa berdasarkan IDM 2014 — string
  - `tot_teacher`: Jumlah Guru di sekolah — numeric
  - `tot_pns`: Jumlah guru PNS di sekolah — numeric
  - `tot_nonpns`: Jumlah guru Non-PNS di sekolah — numeric
  - `tot_nuptk`: Jumlah guru dengan NUPTK di sekolah — numeric
  - `tot_certif`: Jumlah guru bersertifikasi di sekolah — numeric
  - `tot_sktk`: Jumlah guru yang menerima tunjangan khusus — numeric
  - `tot_sktk_pns`: Jumlah guru PNS yang menerima tunjangan khusus — numeric
  - `tot_sktk_nonpns`: Jumlah guru Non-PNS yang menerima tunjangan khusus — numeric
  - `num_stud`: Jumlah murid di sekolah — numeric

#### file_6_2017.dta
- **Cases**: 1993
- **Variables**: 15
- **Variables**:
  - `kab_code`: ID BPS Kabupaten — string
  - `kec_code`: ID BPS Kecamatan — string
  - `desa_code`: ID BPS Desa — string
  - `idm_2014`: Status desa berdasarkan IDM 2014 — string
  - `tot_teacher`: Jumlah Guru di sekolah — numeric
  - `tot_pns`: Jumlah guru PNS di sekolah — numeric
  - `tot_nonpns`: Jumlah guru Non-PNS di sekolah — numeric
  - `tot_nuptk`: Jumlah guru dengan NUPTK di sekolah — numeric
  - `tot_nuptk_pns`: number of pns teachers with nuptk in school — numeric
  - `tot_nuptk_nonpns`: number of non pns teachers with nuptk in school — numeric
  - `tot_certif`: Jumlah guru bersertifikasi di sekolah — numeric
  - `tot_sktk`: Jumlah guru yang menerima tunjangan khusus — numeric
  - `tot_sktk_pns`: Jumlah guru PNS yang menerima tunjangan khusus — numeric
  - `tot_sktk_nonpns`: Jumlah guru Non-PNS yang menerima tunjangan khusus — numeric
  - `num_stud`: Jumlah murid di sekolah — numeric

#### file_6_2018.dta
- **Cases**: 2004
- **Variables**: 20
- **Variables**:
  - `kab_code`: ID BPS Kabupaten — string
  - `kec_code`: ID BPS Kecamatan — string
  - `desa_code`: ID BPS Desa — string
  - `idm_2014`: Status desa berdasarkan IDM 2014 — string
  - `idm_2018`: village status according to IDM_2018 — string
  - `tot_teacher`: Jumlah Guru di sekolah — numeric
  - `tot_pns`: Jumlah guru PNS di sekolah — numeric
  - `tot_nonpns`: Jumlah guru Non-PNS di sekolah — numeric
  - `tot_nuptk`: Jumlah guru dengan NUPTK di sekolah — numeric
  - `tot_nuptk_pns`: number of pns teachers with nuptk in school — numeric
  - `tot_nuptk_nonpns`: number of non pns teachers with nuptk in school — numeric
  - `tot_certif`: Jumlah guru bersertifikasi di sekolah — numeric
  - `tot_sktk`: Jumlah guru yang menerima tunjangan khusus — numeric
  - `tot_sktk_pns`: Jumlah guru PNS yang menerima tunjangan khusus — numeric
  - `tot_sktk_nonpns`: Jumlah guru Non-PNS yang menerima tunjangan khusus — numeric
  - `num_stud`: Jumlah murid di sekolah — numeric
  - `rt_bin`: Rerata nilai UN 2015/2016 untuk mata pelajaran Bahasa Indonesia — numeric
  - `rt_mat`: Rerata nilai UN 2015/2016 untuk mata pelajaran Matematika — numeric
  - `rt_ipa`: Rerata nilai UN 2015/2016 untuk mata pelajaran IPA — numeric
  - `rt_tot`: Rerata nilai UN 2015/2016 untuk seluruh mata pelajaran — numeric

#### file_7.dta
- **Cases**: 203
- **Variables**: 36
- **Variables**:
  - `kab_id`: ID BPS Kabupaten — string
  - `kec_id`: ID BPS Kecamatan — string
  - `desa_id`: ID BPS Desa — string
  - `kelompok`: Kelompok Perlakuan — string
  - `tgl_meet2`: Sosialisasi - Tanggal pertemuan — string
  - `part_l_meet2`: Sosialisasi - Jumlah peserta laki-laki — numeric
  - `part_p_meet2`: Sosialisasi - Jumlah peserta perempuan — numeric
  - `part_total_meet2`: Sosialisasi - Total peserta — numeric
  - `tgl_meet6`: Gabungan - Tanggal pertemuan — string
  - `part_l_meet6`: Gabungan - Jumlah peserta laki-laki — numeric
  - `part_p_meet6`: Gabungan - Jumlah peserta perempuan — numeric
  - `part_total_meet6`: Gabungan - Total peserta — numeric
  - `tgl_meet7`: SPL & KPL - Tanggal pertemuan — string
  - `part_l_meet7`: SPL & KPL - Jumlah peserta laki-laki — numeric
  - `part_p_meet7`: SPL & KPL - Jumlah peserta perempuan — numeric
  - `part_total_meet7`: SPL & KPL - Total peserta — numeric
  - `tgl_meet8`: Amandemen ke-1 - Tanggal pertemuan — string
  - `part_l_meet8`: Amandemen ke-1 - Jumlah peserta laki-laki — numeric
  - `part_p_meet8`: Amandemen ke-1 - Jumlah peserta perempuan — numeric
  - `part_unidentified_meet8`: Amandemen ke-1 - Jumlah peserta dengan gender tidak teridentifikasi — numeric
  - `part_total_meet8`: Amandemen ke-1 - Total peserta — numeric
  - `tgl_score1`: PRB Pertama - Tanggal pertemuan — string
  - `part_l_score1`: PRB Pertama - Jumlah peserta laki-laki — numeric
  - `part_p_score1`: PRB Pertama - Jumlah peserta perempuan — numeric
  - `part_unidentified_score1`: PRB Pertama - Jumlah peserta dengan gender tidak teridentifikasi — numeric
  - `part_total_score1`: PRB Pertama - Total peserta — numeric
  - `tgl_score2`: PRB Pertengahan - Tanggal pertemuan — string
  - `part_l_score2`: PRB Pertengahan - Jumlah peserta laki-laki — numeric
  - `part_p_score2`: PRB Pertengahan - Jumlah peserta perempuan — numeric
  - `part_unidentified_score2`: PRB Pertengahan - Jumlah peserta dengan gender tidak teridentifikasi — numeric
  - `part_total_score2`: PRB Pertengahan - Total peserta — numeric
  - `tgl_score3`: PRB Terakhir (Mar 2018) - Tanggal pertemuan — string
  - `part_l_score3`: PRB Terakhir (Mar 2018) - Jumlah peserta laki-laki — numeric
  - `part_p_score3`: PRB Terakhir (Mar 2018) - Jumlah peserta perempuan — numeric
  - `part_unidentified_score3`: PRB Terakhir (Mar 2018) - Jumlah peserta dengan gender tidak teridentifikasi — numeric
  - `part_total_score3`: PRB Terakhir (Mar 2018) - Total peserta — numeric

#### file_8.dta
- **Cases**: 2868
- **Variables**: 7
- **Variables**:
  - `kelompok`: Kelompok Perlakuan — string
  - `id_guru`: ID Guru pada data monitoring — string
  - `id_teacher_fin`: ID Guru pada survey KIAT Guru — string
  - `panel_fin`: Status guru yang ditemukan pada survey KIAT Guru dan data monitoring — categorical (Non-panel teacher, Panel teacher (found in baseline and endline))
  - `note_rev`: Status data guru — categorical (Matched, Hanya ditemukan di data monitoring, Hanya ditemukan di survey KIAT Guru)
  - `move_2`: Guru pindah dari sekolah KG — categorical (Ya)
  - `variabl0`: Guru tambahan — categorical (Ya)


## Summary Statistics

| File Category | Number of Files | Total Cases (Approx.) | Total Variables (Approx.) |
|---------------|----------------|----------------------|---------------------------|
| Implementation & Timeline | 1 | ~200 | ~20 |
| Teacher Attendance | 4 | ~203,000 | ~312 |
| Scorecard Evaluations | 5 | ~58,000 | ~114 |
| School Characteristics | 3 | ~6,000 | ~48 |
| Meeting Participation | 1 | ~200 | ~36 |
| Reference Data | 1 | ~3,000 | ~7 |
| **Total** | **15** | **~270,400** | **~537** |

---

## Data File Categories

### 1. Implementation and Timeline Data
- **file_1.dta**: Contains information about when and how KIAT Guru activities were implemented across schools

### 2. Teacher Attendance Data
This category includes multiple sources of attendance data:
- **Manual forms (DHG)**: Traditional paper-based attendance records
- **Scorecard indicators (FLG)**: Attendance metrics from scorecard evaluations
- **Verification records (FPKG)**: Cross-verification of attendance data
- **Camera-based records**: Automated attendance tracking using camera systems (largest dataset with ~190,000 records)

### 3. Scorecard Evaluation Data
Tracks the performance evaluation system:
- **Initial scorecards**: First-time establishment of scorecards for teachers and principals
- **Revised scorecards**: Updates after evaluation meetings
- **Monthly scores**: Aggregated monthly performance scores

### 4. School Characteristics Data
Annual snapshots of school-level information across three academic years (2015/2016, 2016/2017, 2017/2018)

### 5. Meeting Participation Data
Records of who participated in KIAT Guru program meetings

### 6. Reference Data
Crosswalk files for matching teacher IDs across different data sources

---

## How to Use This Dictionary

1. **Accessing Variable Details**: To view detailed variable descriptions for each file, visit the [World Bank Data Dictionary](https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary) and click on the specific file name.

2. **File Naming Convention**: 
   - Files are named with descriptive prefixes: `file_1`, `file_2_`, `file_3_`, `file_6_`, `file_7`, `file_8`
   - Suffixes indicate data type: `dhg` (manual attendance), `flg` (scorecard), `fpkg` (verification), `kiat_kamera` (camera-based), `guruawal` (initial teacher), `gururev` (revised teacher), `kepsekawal` (initial principal), `kepsekrev` (revised principal), `nilaiflg` (scores)
   - Year suffixes for school characteristics: `_2016`, `_2017`, `_2018`

3. **Updating This Document**: As you access variable details from the World Bank site, replace the `*[To be populated from data dictionary]*` placeholders with actual variable names and descriptions.

4. **Data File Format**: All files are in Stata format (.dta) and can be opened using Stata, R (with `haven` package), or Python (with `pandas.read_stata()`).

5. **Linking Data Files**: 
   - Use `file_8.dta` (Teacher ID concordance) to link teacher records across different files
   - School identifiers should be consistent across files within the same academic year
   - Attendance data can be linked using teacher IDs and dates

---

## Key Features of Process Monitoring Data

### Attendance Tracking
The dataset includes multiple methods of tracking teacher attendance:
- **Manual records**: Traditional paper-based tracking (DHG forms)
- **Camera-based**: Automated daily attendance records (largest component)
- **Verification**: Cross-checking mechanisms (FPKG)
- **Scorecard integration**: Attendance metrics incorporated into performance scorecards

### Scorecard System
The scorecard evaluation system tracks:
- Initial establishment of performance indicators
- Revisions after evaluation meetings
- Monthly aggregation of scores
- Separate tracking for teachers and school principals

### Temporal Coverage
- School characteristics: Three academic years (2015/2016, 2016/2017, 2017/2018)
- Attendance: Daily records throughout the monitoring period
- Scorecards: Multiple evaluation cycles

---

## References

- **World Bank Microdata Library**: https://microdata.worldbank.org/index.php/catalog/4342
- **Data Dictionary**: https://microdata.worldbank.org/index.php/catalog/4342/data-dictionary
- **DOI**: https://doi.org/10.48529/y49e-tr27

---

*Last Updated: [Date to be updated when variables are populated]*

