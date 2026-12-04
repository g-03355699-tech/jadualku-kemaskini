# Jadualku

**Jadual waktu dan jadual ganti (relief) sekolah, sebagai program Windows.**

Jadualku mengimport jadual yang disusun dalam aSc Timetables, memaparkannya kepada semua guru,
dan mencadangkan guru ganti yang paling sesuai setiap kali ada guru tidak hadir. Ia dipasang
pada **satu komputer** di sekolah, dan semua datanya kekal pada komputer itu.

**[Laman pengenalan](https://g-03355699-tech.github.io/jadualku-kemaskini/)** · **[Panduan mula](https://g-03355699-tech.github.io/jadualku-kemaskini/panduan.html)** ·
**[Manual penggunaan (PDF)](https://g-03355699-tech.github.io/jadualku-kemaskini/Manual-Penggunaan-Jadualku.pdf)** ·
**[Cara melanggan](https://g-03355699-tech.github.io/jadualku-kemaskini/langganan.html)** · **[Muat turun versi terkini](https://github.com/g-03355699-tech/jadualku-kemaskini/releases/latest)** ·
[Catatan versi](https://github.com/g-03355699-tech/jadualku-kemaskini/releases)

[![Halaman Relief: guru tidak hadir, cadangan guru ganti dan grid semua guru](docs/gambar/relief.png)](https://g-03355699-tech.github.io/jadualku-kemaskini/)

Gambar daripada program yang sebenar, dengan sekolah dan nama guru rekaan.

## Apa yang boleh dibuat

- **Jadual untuk semua guru**: jadual setiap guru, kelas dan bilik dengan carian dan PDF, jadual
  induk, serta relief sendiri minggu ini. Guru tidak perlu log masuk.
- **Relief harian**: tandakan guru tidak hadir, semak cadangan (guru paling lapang dahulu,
  mengikut had beban dan peranan), dan luluskan satu per satu atau semua sekali gus.
- **Slip relief** sebagai PDF atau teks WhatsApp, termasuk slip untuk staf bukan guru.
- **Jadual Ganti dan laporan bulanan** yang boleh dilihat oleh semua.
- **Mod peperiksaan**, kelas dikecualikan, staf ganti, guru baharu, dan jana automatik.
- **Borang e-Relief** (pilihan): guru melaporkan ketidakhadiran dari telefon, termasuk tidak
  hadir sebahagian hari dan dokumen sokongan. Borang, helaian jadual ganti dan folder Google
  Drive untuk sandaran dan PDF disediakan dalam akaun Google sekolah sendiri.
- **Ubah Jadual**: pindahkan satu waktu terus dalam Jadualku, tanpa mengeksport semula.
- **Perkongsian** (pilihan): guru membuka Jadualku dengan telefon dalam rangkaian sekolah.
- **Sandaran harian**, pakej data untuk berpindah komputer, dan **kemas kini automatik**.

Senarai penuh dan gambar: [laman pengenalan](https://g-03355699-tech.github.io/jadualku-kemaskini/).

## Lesen

- **Percubaan 30 hari** dengan semua ciri, bermula sendiri apabila Jadualku dipasang.
- **Lesen untuk satu sekolah: RM200 setahun, atau RM350 untuk dua tahun.** Ia terikat pada
  nama sekolah (bukan pada komputer). Lesen ialah teks yang ditampal di Tetapan → Lesen; ia
  disemak oleh program itu sendiri, tanpa internet. Ada tempoh ihsan 14 hari selepas tarikh
  tamat.
- **Data sekolah tidak pernah dikunci.** Selepas percubaan atau lesen tamat, jadual, Jadual
  Ganti, laporan, PDF, sandaran dan eksport pakej data terus berfungsi; kerja baharu (rekod
  tidak hadir dan relief baharu, jana automatik, penghantaran ke Google Sheet, import jadual
  dan Ubah Jadual) disekat sehingga lesen dipasang.
- **Mendapatkan lesen**: Ibrahim bin Kadri, telefon atau WhatsApp 019-300 2591, e-mel
  brahym@gmail.com. Beri nama sekolah tepat seperti di Tetapan → Sekolah. Langkah demi
  langkah: [Cara melanggan](https://g-03355699-tech.github.io/jadualku-kemaskini/langganan.html).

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
4. [Panduan mula](https://g-03355699-tech.github.io/jadualku-kemaskini/panduan.html) membawa anda hingga slip relief pertama, dan halaman
   **Panduan** di dalam program (menu Tentang) menerangkan setiap halaman.

Berpindah dari komputer lain? Pada skrin pertama, buka **Berpindah dari komputer lain?
Pulihkan pakej data** dan pilih pakej yang dieksport dari komputer lama.

## Perkara yang patut diketahui

- **Jadualku terus berjalan selepas tetingkapnya ditutup**, sebagai ikon di sebelah jam
  Windows, supaya jana automatik dan sandaran harian tidak terhenti. Klik kanan ikon itu untuk
  **Keluar**, atau untuk menghidupkan **Mula bersama Windows**.
- **Kemas kini dipasang sendiri** apabila Jadualku dimulakan semula. Data disalin dahulu dan
  tidak disentuh.
- **Guru lain** boleh membuka Jadualku dari telefon atau komputer lain pada Wi-Fi sekolah
  selepas superadmin menghidupkan Tetapan → Perkongsian. Kali pertama, Windows bertanya sama
  ada Jadualku dibenarkan menerima sambungan: pilih rangkaian Private dan tekan Allow.
  Sambungan ini tidak disulitkan (http), jadi gunakannya dalam rangkaian sekolah sahaja.
- **Sandaran**: data disalin setiap hari pada komputer yang sama. Tetapkan salinan kedua di
  Tetapan → Sandaran (folder Google Drive atau folder lain), kerana cakera yang rosak
  menghilangkan data bersama sandarannya.
- **Lupa kata laluan superadmin**: klik kanan ikon Jadualku di sebelah jam → Lupa kata laluan
  superadmin. Ini hanya boleh dibuat pada komputer itu sendiri.

## Menyahpasang

Settings → Apps → Jadualku → Uninstall. Data sekolah **tidak** dibuang; ia kekal dalam
`%APPDATA%\Jadualku` sehingga folder itu dipadam dengan tangan.

## Tentang repositori ini

Repositori ini menyimpan pemasang Jadualku untuk Windows dan fail kemas kininya (halaman
**Releases**; program yang dipasang menyemaknya untuk versi baharu), serta laman pengenalan
dalam folder `docs/`. Tiada kod sumber dan tiada data sekolah di sini.

© 2026 Ibrahim bin Kadri.
