# Log Ide Fitur untuk DTETI SuperApp 🚀

Selamat datang di template repository untuk Studi Kasus 0.

## Deskripsi Singkat SuperApp

DTETI Kampus SuperApp adalah aplikasi fiktif yang bertujuan untuk mengintegrasikan berbagai layanan dan informasi penting bagi mahasiswa dan staf DTETI UGM dalam satu platform yang mudah diakses.

## Format Pengajuan Ide Fitur

Mohon ajukan ide fitur dengan format berikut di bawah salah satu kategori yang paling sesuai.
Tambahkan ide Anda sebagai satu blok entri baru.

Format & Contoh Pengajuan Ide Fitur:

* **Nama Fitur:** Project Makan Bergizi Gratis [Nama Fitur yang diusulkan]
* **Deskripsi Singkat:** Fitur ini memungkinkan mahasiswa untuk mendapatkan makanan bergizi yang masih segar secara gratis setiap hari kerja di kampus. [Deskripsi Singkat]
* **Target Pengguna Utama:** Mahasiswa S1 & S2 DTETI [Contoh lain: Dosen, Staf, Alumni]
* **Value Proposition:** Meningkatkan kesehatan mahasiswa dan mengurangi tingkat kekerasan. [Contoh lain: Mempermudah akses informasi, Meningkatkan kolaborasi antar mahasiswa]
* **Diajukan oleh:** 123456

## Kategori Ide Fitur

Silakan tambahkan ide fitur Anda di bawah kategori yang paling sesuai. Jika Anda merasa fitur tersebut tidak cocok dengan kategori yang ada, silakan tambahkan di bagian "Ide Inovatif Lainnya". Lakukan penulisan markdown dengan baik, menghindari violation pada format markdown.



### B. Navigasi & Informasi Kampus 🗺️
# Ide Fitur: Notif Event Mahasiswa 
Tujuan: Memberi pemberitahuan singkat kepada mahasiswa tentang event kampus (seminar, workshop, pendaftaran, deadline tugas).

1. Ringkasan Fitur
	- Notifikasi push in-app dan/atau email untuk event yang diikuti atau relevan.
	- Pilihan preferensi: semua event / hanya yang diikuti / hanya fakultas/program.

2. Alur Sederhana
	- Admin/penyelenggara bikin event (judul, deskripsi singkat, tanggal/waktu, lokasi, tag).
	- Mahasiswa bisa "ikuti" event atau memilih kategori.
	- Sistem mengirim notifikasi pengingat 24 jam dan 1 jam sebelum event, serta pengumuman pendaftaran dibuka/ditutup.

3. UI Minimal
	- Halaman Event: daftar event dengan tombol "Ikuti".
	- Halaman Notifikasi: daftar notifikasi terbaru, status terbaca/terkirim.
	- Preferensi Notif di Profil: on/off push, on/off email, kategori.

4. Backend Minimal
	- Tabel Event: id, title, summary, start_datetime, end_datetime, location, tags, organizer_id.
	- Tabel Subscriptions: user_id, event_id, category_pref.
	- Tabel Notifications: id, user_id, event_id, type, send_time, status.
	- Job scheduler: check events and enqueue notifikasi pada waktu yang ditentukan (24h, 1h).

5. Notifikasi
	- Channel: in-app push (required), email (optional).
	- Konten singkat: [Waktu] Judul Event — Lokasi. Tombol "Lihat".

6. Contoh Pesan
	- Pengingat 24 jam: "Besok 14:00 — Seminar AI: Dasar hingga Lanjut. Lokasi: Aula B. Lihat detail."
	- Pendaftaran dibuka: "Pendaftaran Seminar X dibuka. Daftar sekarang."

7. Prioritas Implementasi (MVP)
	- CRUD event + tombol Ikuti.
	- Scheduler sederhana mengirim notifikasi in-app 24h dan 1h.
	- Halaman notifikasi dan mark-as-read.

8. Acceptance Criteria
	- Mahasiswa yang mengikuti event menerima notifikasi in-app pada waktu yang ditentukan.
	- Notifikasi dapat ditandai terbaca dan tampil di halaman notifikasi.

```
