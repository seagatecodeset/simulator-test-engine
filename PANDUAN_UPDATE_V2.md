# Panduan memperbarui simulator Toyota 2KD-FTV di Streamlit Community Cloud

**Versi V2 — revisi tren RPM dan definisi injeksi (16 November 2026).**

## 1. Apa yang diperbaiki?

1. **Grafik RPM diperluas sampai 3.800 rpm**. Titik tetap: 1.250, 1.500, 1.750, 2.000, 2.250, 2.500, 2.750, 3.000, 3.250, 3.400, 3.600, 3.800 rpm, ditambah RPM pilihan pengguna. Wilayah di atas 2.250 rpm diarsir, karena **tidak ada titik PNM** di wilayah tersebut.
2. **Kurva acuan mesin 2WD awal** dijelaskan: 192 Nm pada 1.200–3.000 rpm; 65 kW pada 3.800 rpm. Interpolasi torsi dari 3.000–3.800 rpm adalah **asumsi kurva nominal**, bukan data pengukuran lengkap dari Toyota. Angka pabrikan **diimposisikan sebagai target** pada mode torsi-target, bukan merupakan validasi model pada titik rating.
3. **Empat mode simulasi** kini dibedakan:
   - **Torsi target per RPM:** dua bahan bakar dihitung mencapai torsi target pada masing-masing RPM; massa injeksi bervariasi mengikuti kebutuhan kerja.
   - **Injeksi skenario = B0 pada masing-masing RPM:** B0 dihitung untuk torsi target; campuran mendapat jumlah mg/siklus yang sama **pada RPM tersebut**. Besarnya berubah antarputaran.
   - **Massa injeksi konstan:** input pengguna dalam **mg/siklus/silinder** untuk B0 dan campuran pada seluruh rentang RPM. Karena jumlah siklus per waktu meningkat bersama RPM, laju kg/jam akan naik bila tidak dibatasi.
   - **Laju massa bahan bakar konstan:** input pengguna dalam **kg/jam total mesin** untuk B0 dan campuran pada seluruh rentang RPM. Massa mg/siklus/silinder turun ketika RPM meningkat bila tidak dibatasi.
4. **Audit injeksi ditambahkan:** grafik mg/siklus/silinder dan kg/jam, tabel angka *requested vs actual*, serta peringatan ketika pembatasan udara/AFR memotong suplai yang diminta.
5. **Penjelasan BMEP:** berkurangnya BMEP setelah sekitar 3.000 rpm tidak berarti daya langsung menurun. Daya mengikuti perkalian torsi dan RPM.
6. **Satu set tes baru** memeriksa perilaku kedua jenis injeksi konstan dan profil referensi 2WD.

## 2. Cara update di GitHub (untuk aplikasi yang sudah online)

1. Unduh lalu **ekstrak** ZIP versi V2.
2. Buka repository GitHub yang saat ini digunakan oleh Streamlit Community Cloud. Pastikan Anda berada di branch yang dipakai aplikasi, umumnya `main`.
3. Cadangkan kode lama jika perlu, misalnya melalui commit atau branch terpisah.
4. Pada halaman root repository, pilih **Add file → Upload files**.
5. Unggah **dua file pengganti wajib**: `physics.py` dan `streamlit_app.py`, pada **root repo** (bukan di dalam folder tambahan). GitHub akan menampilkan file yang diperbarui.
6. Klik **Commit changes**. Setelah commit, Streamlit Community Cloud biasanya akan membangun ulang aplikasi dari GitHub. Buka aplikasi, tunggu proses selesai lalu refresh halaman.
7. Untuk paket lengkap, unggah juga `tests/test_modes_v2.py` (ke folder `tests`) dan dokumen `PANDUAN_UPDATE_V2.md`. `requirements.txt` **tidak perlu diubah** jika sudah sesuai dengan paket V1.
8. Pada sidebar Streamlit, lihat tulisan **V2**. Coba pengaturan `B50`, beban `100%`, RPM fokus `3.400` kemudian klik **Jalankan simulasi**. Buka tab *Kurva performa* untuk melihat sampai 3.800 rpm dan grafik injeksi.

**Catatan:** Jangan mengunggah file ZIP sebagai satu berkas ke repository lalu berharap Streamlit mengekstraknya sendiri. Unggah isinya. Perubahan ini tidak memerlukan migrasi database maupun server milik Anda.

## 3. Uji tampilan sederhana setelah update

- **Mode Torsi target, beban 100%:** tren daya referensi nominal terus meningkat hingga titik 65 kW @ 3.800 rpm, sedangkan BMEP/torsi dapat menurun setelah 3.000 rpm. Ini sesuai **profil rating yang dipaksakan sebagai target**; bukan verifikasi mesin aktual.
- **Mode Injeksi skenario = B0 per RPM:** grafik mg/siklus untuk B0 dan skenario bertumpuk, tetapi nilai antar-RPM tidak tetap.
- **Mode Massa injeksi konstan, input 20 mg/siklus/silinder:** grafik mg/siklus datar; grafik kg/jam cenderung naik dengan RPM.
- **Mode Laju massa konstan, input 5 kg/jam:** grafik kg/jam datar; grafik mg/siklus turun terhadap RPM.
- Jika input melampaui batas suplai bahan bakar berdasarkan udara dalam model, akan muncul peringatan. Dalam kondisi ini mode konstan tidak tercapai sepenuhnya; lihat tabel **requested** versus **actual**.

## 4. Batasan ilmiah penting

- **Data PNM** mencakup 1.250–2.250 rpm. Hasil di atasnya adalah hasil persamaan dan asumsi model. Dataset PNM **tidak dipakai** untuk menginterpolasi ataupun memaksa kurva di atas 2.250 rpm.
- **Data fuel consumption PNM tetap diabaikan** karena satuannya diragukan. BSFC/BTE adalah keluaran model matematis, bukan hasil validasi terhadap konsumsi eksperimen.
- Kurva referensi full-load di kode menggunakan 192 Nm sampai 3.000 rpm dan interpolasi linier ke torsi ekuivalen 65 kW pada 3.800 rpm. Ini penyederhanaan dari spesifikasi Toyota 2WD generasi awal.
- Pengaturan **load** pada mode fixed-fuel masih menjadi input perkiraan untuk model turbo, SOI dan lainnya. Belum ada model ECU tertutup yang menyetel boost/injeksi menurut torsi aktual. Oleh sebab itu, kurva fixed-fuel merupakan **analisis sensitivitas**, bukan ramalan kurva mesin hasil dynotest.
- Model 0D/Hardenberg–Hase/Wiebe/Woschni menggunakan sejumlah koreksi semi-empiris dan parameter asumsi. Tanpa data boost/injection/airflow/in-cylinder pressure, model tidak dapat diklaim tervalidasi terhadap 2KD-FTV pada seluruh rentang RPM.
- Indeks NOx dan smoke belum dapat disamakan dengan konsentrasi NOx (ppm) atau smoke eksperimen.

## 5. Referensi teknis

- Toyota, *New Features – 2KD-FTV Engine*, halaman 18–19: https://toyotamanuals.gitlab.io/pz471-zx006-ca/htmlweb/ncf/ncf210e/m_nf_0018.pdf
- Heywood, J.B. (2018). *Internal Combustion Engine Fundamentals*, 2nd Edition.
- Streamlit Community Cloud: https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy

## 6. Pengujian di komputer pengembang (opsional)

```bash
python verifikasi_paket.py
python -m unittest discover -s tests -v
python -m streamlit run streamlit_app.py
```

Untuk mengganti Python versi pada Community Cloud yang **sudah** dideploy, ikuti prosedur resmi penghapusan dan deployment ulang; jangan mengandalkan `runtime.txt`. Anda **tidak perlu** mengganti Python hanya untuk pembaruan V2 ini apabila aplikasi sebelumnya sudah berjalan.
