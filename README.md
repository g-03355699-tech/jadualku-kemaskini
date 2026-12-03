# Memasang Jadualku pada komputer sekolah

Jadualku ialah program Windows untuk jadual waktu dan jadual ganti (relief) sekolah. Ia
dipasang pada **satu komputer** di sekolah, biasanya komputer pejabat atau komputer penolong
kanan, dan semua datanya kekal pada komputer itu.

## Apa yang diperlukan

- Windows 10 atau 11 (64-bit), kira-kira 400 MB ruang cakera.
- Eksport **XML** jadual sekolah daripada aSc Timetables
  (File → Export → aSc Timetables XML).
- Internet tidak wajib. Ia diperlukan hanya untuk senarai cuti, kemas kini program, dan
  sambungan Google Sheet jika sekolah memakainya.

## Memasang

1. Muat turun `Jadualku-Setup-<versi>.exe` daripada
   <https://github.com/g-03355699-tech/jadualku-kemaskini/releases/latest>.
2. Jalankan fail itu. Tiada hak pentadbir Windows diperlukan.
3. Jika Windows memaparkan **"Windows protected your PC"**: tekan **More info**, kemudian
   **Run anyway**. Amaran ini muncul kerana pemasang belum ditandatangani dengan sijil
   berbayar; pastikan fail itu dimuat turun daripada alamat di atas.
4. Jadualku dibuka sendiri selepas dipasang, dan pintasannya ada pada Desktop dan menu Start.

## Kali pertama

1. **Sediakan Jadualku**: isi nama sekolah, pilih negeri, dan cipta akaun superadmin. Catat
   kata laluannya.
2. **Import jadual**: di Tetapan → Jadual waktu, pilih fail XML aSc dan tekan Import.
3. Semak jadual seorang guru. Jika harinya tersasar sehari, betulkan minggu persekolahan di
   Tetapan → Sekolah.
4. Halaman **Panduan** di dalam program (menu Tentang) menerangkan selebihnya.

Berpindah dari komputer lain? Pada skrin pertama, buka **Berpindah dari komputer lain?
Pulihkan pakej data** dan pilih pakej yang dieksport dari komputer lama.

## Perkara yang patut diketahui

- **Jadualku terus berjalan selepas tetingkapnya ditutup**, sebagai ikon di sebelah jam
  Windows, supaya jana automatik dan sandaran harian tidak terhenti. Klik kanan ikon itu untuk
  **Keluar**, atau untuk menghidupkan **Mula bersama Windows**.
- **Kemas kini dipasang sendiri** apabila Jadualku dimulakan semula. Data tidak disentuh.
- **Guru lain** boleh membuka Jadualku dari telefon atau komputer lain pada Wi-Fi sekolah
  selepas superadmin menghidupkan Tetapan → Perkongsian. Kali pertama, Windows bertanya sama
  ada Jadualku dibenarkan menerima sambungan: pilih rangkaian Private dan tekan Allow.
- **Sandaran**: data disalin setiap hari pada komputer yang sama. Tetapkan salinan kedua di
  Tetapan → Sandaran (folder Google Drive atau folder lain), kerana cakera yang rosak
  menghilangkan data bersama sandarannya.
- **Lupa kata laluan superadmin**: klik kanan ikon Jadualku di sebelah jam → Lupa kata laluan
  superadmin. Ini hanya boleh dibuat pada komputer itu sendiri.

## Menyahpasang

Settings → Apps → Jadualku → Uninstall. Data sekolah **tidak** dibuang; ia kekal dalam
`%APPDATA%\Jadualku` sehingga folder itu dipadam dengan tangan.

## Tentang repositori ini

Repositori ini hanya menyimpan pemasang Jadualku untuk Windows dan fail kemas kininya; program
yang dipasang menyemak halaman **Releases** di sini untuk versi baharu. Tiada kod sumber dan
tiada data sekolah di sini.
