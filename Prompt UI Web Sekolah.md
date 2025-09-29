# Prompt UI Web Sekolah – Admin, Guru, Siswa (Lengkap per Menu)

> Gunakan setiap blok prompt apa adanya saat membuat desain/mockup UI (mis. Figma) atau saat meminta AI image generator. Semua prompt sudah mencakup gaya visual elegan & modern, states (loading/empty/error), dan microinteractions.

---



##  ADMIN – Prompt per Menu

### 1) Dashboard Admin

**Prompt:**
"Tampilan **Dashboard Admin** web sekolah. Hero KPI cards (Jumlah Siswa, Guru, Kelas, Mapel), grafik garis **kehadiran mingguan**, bar chart **distribusi nilai per mapel**, tabel **pengumuman terbaru**, dan **to-do admin**. Sidebar: Dashboard, Siswa, Guru, Kelas, Mapel, Jadwal, Nilai, Absensi, Ekskul, Pengumuman, Pengguna/Role, Laporan, Pengaturan, Audit Log. Topbar: global search, notifikasi, user avatar. Sertakan quick actions (Tambah Siswa, Buat Pengumuman). States: loading skeleton untuk cards & charts; empty state dengan ilustrasi; error banner. Gaya elegan modern sesuai Design System."

### 2) Manajemen Siswa

**Prompt:**
"Halaman **Manajemen Siswa**: tabel data dengan kolom Foto, NISN, Nama, Kelas, Email, Status; fitur filter (kelas/angkatan), global search, bulk actions (import CSV, export, kirim akun), row actions (detail, edit, nonaktifkan). Panel kanan slide-over untuk **Form Tambah/Edit Siswa**: field lengkap (identitas, kontak, alamat, orang tua, akun). Sertakan tab di halaman detail: Profil, Riwayat Nilai, Absensi, Ekskul, Dokumen. States: validasi form, progress upload foto, empty state (belum ada siswa), dan konfirmasi hapus. Gaya elegan modern."

### 3) Manajemen Guru

**Prompt:**
"Halaman **Manajemen Guru**: kartu/daftar dengan foto, NIP, Nama, Mapel Utama, Status. Filter berdasarkan mapel/role (wali kelas/pembina ekskul). Detail guru menampilkan biodata, jadwal mengajar, mapel diampu, kelas bimbingan, serta riwayat penilaian. Aksi: tambah, import, export, reset password. Sisipkan komponen **badge** untuk role tambahan. Sertakan slide-over form tambah/edit guru."

### 4) Kelas

**Prompt:**
"Halaman **Kelas**: grid cards tiap kelas (X IPA 1, X IPA 2, ...), menampilkan Wali Kelas, jumlah siswa, jadwal ringkas hari ini. Klik kartu membuka **detail kelas**: roster siswa (tabel), pengumuman kelas, jadwal mingguan (calendar view), dan dokumen kelas. Aksi: tambah kelas, set wali kelas, pindah siswa antar kelas (drag & drop)."

### 5) Mata Pelajaran (Mapel)

**Prompt:**
"Halaman **Mata Pelajaran**: tabel dengan Kode, Nama Mapel, Tingkat, Guru Pengampu (multi). Tag warna per tingkat. Aksi: tambah mapel, assign guru ke mapel, sinkronisasi kurikulum. Detail mapel memuat deskripsi, silabus, KKM, daftar kelas terkait."

### 6) Jadwal Pelajaran

**Prompt:**
"Halaman **Jadwal**: tampilan kalender **mingguan** (grid Senin–Sabtu) dengan slot mapel per kelas & guru. Ada tab toggle: By Kelas / By Guru / By Ruang. Drag & drop untuk mengatur ulang jadwal, deteksi konflik (dialog peringatan). Form tambah jadwal: pilih kelas, mapel, guru, hari, jam, ruang. Sertakan mini heatmap jam padat."

### 7) Nilai (Rekap Administratif)

**Prompt:**
"Halaman **Rekap Nilai**: tabel pivotable (Siswa x Mapel x Semester) dengan kolom Tugas, UTS, UAS, Akhir; filter kelas, semester, mapel. Import nilai (CSV/Excel), validasi KKM, highlight outlier. Grafik ringkasan rata-rata per kelas & mapel. Aksi: kunci nilai, kirim notifikasi ke orang tua."

### 8) Absensi (Rekap)

**Prompt:**
"Halaman **Rekap Absensi**: matrix kalender per siswa (H/I/S/A), filter rentang tanggal, kelas, mapel. Chart persentase kehadiran, daftar siswa dengan absensi rendah. Aksi: koreksi massal, unduh laporan PDF. States: loading data besar, infinite scroll, dan info tooltip legenda."

### 9) Ekstrakurikuler & Keanggotaan

**Prompt:**
"Halaman **Ekstrakurikuler**: kartu tiap ekskul (Logo, Nama, Pembina, Jadwal Latihan). Klik kartu → detail ekskul: anggota (tabel), presensi latihan, pengumuman ekskul, galeri foto. Admin bisa tambah ekskul, kelola keanggotaan (add/remove), atur pembina, dan jadwal."

### 10) Pengumuman / Berita

**Prompt:**
"Halaman **Pengumuman/Blog**: daftar artikel dengan status (draft/published), penulis, tanggal. Editor rich-text (toolbar modern), cover image upload (preview), kategori/tag. Halaman detail artikel publik (preview) dengan SEO meta panel. Workflow: simpan draft, jadwalkan, publish, arsip."

### 11) Pengguna & Role (RBAC)

**Prompt:**
"Halaman **Pengguna & Role**: tabel user (username, nama, role, status, last login). Form pembuatan role dengan granular permissions (checkbox per modul & aksi: read/write/delete/export). Panel audit perubahan role. Aksi cepat: reset password, lock/unlock."

### 12) Laporan

**Prompt:**
"Halaman **Laporan**: katalog report (PDF/Excel) – Nilai per Kelas, Nilai per Mapel, Kehadiran, Aktivitas Ekskul, Aktivitas Pengguna. Filter parameter sebelum generate. Progress bar saat rendering, riwayat unduhan, dan jadwal laporan berkala."

### 13) Pengaturan Sekolah

**Prompt:**
"Halaman **Pengaturan**: tab General (profil sekolah, logo, alamat), Akademik (tahun ajaran, semester aktif, KKM default), Notifikasi (email/WA gateway), Tema (warna & logo), Integrasi (SIS/LMS), Backup & Restore. Tampilkan form terstruktur, guard konfirmasi untuk aksi berisiko."

### 14) Audit Log & Notifikasi

**Prompt:**
"Halaman **Audit Log**: timeline aktivitas (siapa, apa, kapan, dari mana), filter modul/tanggal/user, search cepat. Halaman **Notifikasi**: inbox notifikasi sistem, preferensi notifikasi per pengguna, toggle channel (in-app/email/WA)."

---

##  GURU – Prompt per Menu

### 1) Dashboard Guru

**Prompt:**
"**Dashboard Guru**: salam personal, kartu jadwal mengajar hari ini, daftar kelas yang diampu, shortcut 'Input Nilai' & 'Input Absensi', pengumuman sekolah terbaru. Grafik mini: progres penilaian per kelas. Notifikasi tugas siswa yang belum dinilai."

### 2) Kelas Saya

**Prompt:**
"Halaman **Kelas Saya**: grid kartu kelas yang diampu, masing-masing menampilkan jumlah siswa, pengumuman kelas, dan ringkas nilai terakhir. Klik → detail kelas: tab Siswa (roster + profil singkat), Pengumuman, Materi & Tugas, Nilai, Absensi. Aksi: kirim pengumuman kelas, unduh daftar nilai."

### 3) Jadwal Mengajar

**Prompt:**
"Halaman **Jadwal Mengajar**: kalender mingguan pribadi guru. Kartu sesi menampilkan mapel, kelas, ruang, jam. Aksi: lihat detail sesi, mulai input absensi/nilai dari jadwal. Empty state saat libur."

### 4) Entri Nilai

**Prompt:**
"Halaman **Input Nilai**: tabel per mapel & kelas, kolom Tugas, UTS, UAS, otomatis hitung **Nilai Akhir** & cek **KKM**. Fitur auto-save, validasi angka, bulk paste dari Excel, quick comment per siswa, status terkunci saat sudah disahkan."

### 5) Entri Absensi

**Prompt:**
"Halaman **Input Absensi**: daftar siswa per sesi jadwal, pilihan status H/I/S/A, tombol 'Tandai Semua Hadir', catatan alasan, lampirkan bukti (opsional). Tombol submit dengan snackbar sukses, dan rekap harian."

### 6) Materi & Tugas (LMS Lite)

**Prompt:**
"Halaman **Materi & Tugas**: daftar materi (file/link/video) dan tugas dengan deadline, rubrik penilaian, status pengumpulan siswa, dan tombol **nilai tugas** (modal preview file). Buat materi/tugas baru via editor kaya, dukung embed YouTube/Drive."

### 7) Pengumuman Kelas

**Prompt:**
"Halaman **Pengumuman Kelas**: feed pengumuman khusus kelas-mapel, bisa pin, jadwalkan, dan lampirkan file. Komentar siswa (opsional, moderasi)."

### 8) Ekskul (Pembina)

**Prompt:**
"Halaman **Ekskul (Pembina)**: daftar ekskul yang dibina, kehadiran latihan, pengumuman ekskul, dan pengelolaan anggota."

### 9) Profil & Preferensi

**Prompt:**
"Halaman **Profil Guru**: foto, biodata, mapel, tanda tangan digital, preferensi notifikasi, dan pengaturan tampilan (dark mode)."

---

##  SISWA – Prompt per Menu

### 1) Dashboard Siswa

**Prompt:**
"**Dashboard Siswa**: salam personal, jadwal hari ini, progress nilai per mapel (chip status: di atas/di bawah KKM), ringkasan absensi bulan ini, tugas mendekati deadline, pengumuman terbaru. Quick actions: Lihat Nilai, Lihat Tugas, Ajukan Izin."

### 2) Jadwal

**Prompt:**
"Halaman **Jadwal Siswa**: kalender mingguan, filter by mapel/guru, detil sesi (mapel, ruang, guru). Empty state saat libur, tooltips pergantian jam."

### 3) Nilai

**Prompt:**
"Halaman **Nilai**: tab per semester, kartu per mapel dengan Tugas/UTS/UAS/Nilai Akhir, indikator KKM, grafik garis tren nilai. Aksi: unduh rapor PDF."

### 4) Absensi

**Prompt:**
"Halaman **Absensi**: kalender heatmap hadir/izin/sakit/alpa, statistik persentase, dan fitur **Ajukan Izin** (form dengan unggah bukti)."

### 5) Tugas & Materi

**Prompt:**
"Halaman **Tugas & Materi**: daftar tugas (chip status: belum dikumpulkan/terkumpul/dinilai), detail tugas (deskripsi, rubrik, deadline, lampiran), tombol **unggah jawaban**, preview file. Tab Materi berisi file/link/video yang dapat diunduh/diputar."

### 6) Ekskul

**Prompt:**
"Halaman **Ekskul**: daftar ekskul, status keanggotaan, jadwal latihan, pengumuman ekskul, dan riwayat kehadiran. Aksi: ajukan bergabung/keluar (tergantung periode)."

### 7) Pengumuman

**Prompt:**
"Halaman **Pengumuman**: feed berita sekolah, filter kategori, pencarian, dan detail artikel. Tombol tandai sudah dibaca."

### 8) Profil

**Prompt:**
"Halaman **Profil Siswa**: biodata, kontak, orang tua/wali, kelas, riwayat akademik ringkas, preferensi notifikasi, dan keamanan akun (ganti password, 2FA opsional)."

---

