# **Cara Install Ubuntu Server 24.04 LTS di VirtualBox dari Nol — Panduan Lengkap untuk Pemula DevOps**

*Dokumentasi praktikum DevOps | Ubuntu Server 24.04 LTS \+ Oracle VirtualBox*

---

Kalau kamu baru masuk ke dunia DevOps, salah satu skill pertama yang perlu dikuasai adalah bisa menyiapkan server sendiri. Dan cara paling aman untuk belajar tanpa takut merusak sistem utama? Pakai **Virtual Machine (VM)**.

Di artikel ini, saya akan dokumentasikan secara lengkap bagaimana proses instalasi **Ubuntu Server 24.04 LTS** di dalam **Oracle VM VirtualBox** — dari nol sampai berhasil login ke server. Ini bukan sekadar tutorial teoritis, tapi dokumentasi nyata dari praktikum DevOps yang saya kerjakan, lengkap dengan screenshot setiap langkahnya.

---

## **Kenapa Ubuntu Server? Kenapa VirtualBox?**

**Ubuntu Server** adalah distribusi Linux yang paling banyak digunakan di dunia server. Dikembangkan oleh Canonical, versi 24.04 LTS mendapat dukungan pembaruan keamanan selama 5 tahun — cocok banget untuk belajar maupun production. Di ekosistem DevOps, Ubuntu Server adalah fondasi yang sering dipakai untuk menjalankan Docker, Kubernetes, CI/CD pipeline, dan berbagai tools lainnya.

**VirtualBox** dipilih karena gratis, ringan, dan tersedia di semua platform (Windows, Mac, Linux). Yang paling penting — dengan VM, kita bebas bereksperimen. Kalau ada yang salah, tinggal hapus dan buat ulang tanpa risiko apapun ke sistem utama.

---

## **Spesifikasi VM yang Digunakan**

Sebelum mulai, ini spesifikasi VM yang saya gunakan dalam praktikum ini:

* **Platform:** Oracle VM VirtualBox  
* **ISO:** ubuntu-24.04.4-live-server-amd64.iso (±3.2 GB)  
* **RAM:** 2048 MB (2 GB)  
* **CPU:** 2 Core  
* **Storage:** 20 GB (VDI, Dynamically Allocated)

Untuk RAM, sesuaikan dengan kondisi laptop kamu. Kalau RAM laptop 8 GB, aman pakai 2 GB untuk VM. Kalau 16 GB ke atas, bisa naikkan ke 4 GB biar lebih responsif.

---

## **Langkah-langkah Instalasi**

### **1\. Buka VirtualBox dan Buat VM Baru**

Buka Oracle VM VirtualBox Manager, lalu klik tombol **New** di toolbar atas. Kamu akan masuk ke wizard pembuatan VM baru.

*\[Screenshot: Tampilan awal VirtualBox Manager\]*

### **2\. Konfigurasi Nama, ISO, dan Sistem Operasi**

Di halaman pertama wizard, isi konfigurasi berikut:

* **Name:** Ubuntu Server  
* **ISO Image:** pilih file ubuntu-24.04.4-live-server-amd64.iso yang sudah diunduh  
* **Type:** Linux (otomatis terdeteksi)  
* **Version:** Ubuntu (64-bit) (otomatis terdeteksi)

⚠️ **Penting:** Centang opsi **"Skip Unattended Installation"** agar instalasi bisa dilakukan secara manual dan interaktif. Kalau tidak dicentang, VirtualBox akan mengatur username dan password secara otomatis — dan kamu bisa kesulitan login nantinya (trust me, saya sudah mengalaminya 😅).

*\[Screenshot: Konfigurasi nama VM dan ISO image\]*

### **3\. Konfigurasi Hardware (RAM & CPU)**

Di halaman berikutnya, atur alokasi hardware:

* **Base Memory:** 2048 MB  
* **Processors:** 2 Core

Jangan terlalu pelit soal RAM — Ubuntu Server butuh minimal 1 GB untuk berjalan, tapi 2 GB memberikan pengalaman yang jauh lebih nyaman.

### **4\. Konfigurasi Virtual Hard Disk**

Pilih **Create a Virtual Hard Disk Now** dengan ukuran **20 GB**. Pastikan opsi **Pre-allocate Full Size tidak dicentang** agar disk virtual bersifat dinamis — artinya file-nya tidak langsung memakan 20 GB di storage fisik kamu, tapi akan bertambah sesuai pemakaian.

*\[Screenshot: Konfigurasi Virtual Hard Disk 20 GB\]*

Setelah semua selesai, klik **Finish** dan VM siap di-start\!

---

### **5\. Boot Pertama — Menu GRUB**

Saat VM di-start untuk pertama kali, sistem akan boot dari ISO dan menampilkan menu **GNU GRUB**. Pilih opsi pertama: **Try or Install Ubuntu Server**, lalu tekan Enter.

*\[Screenshot: Menu GNU GRUB\]*

### **6\. Pesan Error Grafis? Jangan Panik\!**

Setelah memilih boot option, kamu mungkin akan melihat beberapa baris teks merah bertuliskan sesuatu tentang `vmwgfx` dan "unsupported hypervisor". Ini adalah warning dari driver grafis yang memang tidak sepenuhnya kompatibel dengan VirtualBox.

**Ini bukan error fatal.** Abaikan saja — installer akan tetap berjalan normal setelah beberapa detik. Ini salah satu hal yang bikin panik pemula, padahal sebenarnya tidak berbahaya sama sekali.

*\[Screenshot: Pesan error vmwgfx — ini normal\!\]*

---

### **7\. Konfigurasi Mirror Repository**

Installer akan menampilkan halaman **Ubuntu Archive Mirror Configuration**. Mirror secara otomatis terdeteksi sebagai `http://id.archive.ubuntu.com/ubuntu/` — ini mirror lokal Indonesia yang sudah optimal. Biarkan default dan klik **Done**.

*\[Screenshot: Konfigurasi mirror Indonesia\]*

Catatan: Proses testing mirror bisa memakan waktu cukup lama. Kalau sudah lebih dari 10 menit tidak ada respons, tekan **Escape** untuk skip — installer tetap bisa lanjut tanpa menunggu testing selesai.

### **8\. Proxy Configuration**

Halaman ini bisa langsung di-skip dengan klik **Done** — kecuali kalau jaringan yang kamu pakai memang memerlukan proxy untuk akses internet.

*\[Screenshot: Proxy Configuration — dikosongkan\]*

---

### **9\. Konfigurasi Storage — Guided Partition**

Di halaman **Guided Storage Configuration**, pilih **Use an entire disk**. Opsi ini akan secara otomatis membagi disk virtual menjadi partisi-partisi yang dibutuhkan sistem. Aktifkan juga **Set up this disk as an LVM group** untuk fleksibilitas manajemen storage di masa depan.

Enkripsi LUKS tidak perlu diaktifkan untuk keperluan belajar.

*\[Screenshot: Guided Storage Configuration\]*

Setelah itu, installer akan menampilkan ringkasan layout partisi yang akan dibuat:

* **/boot** — 1.771 GB (partisi boot)  
* **/** (root) — 10 GB sebagai LVM logical volume  
* **Free space** — 8.222 GB (tersedia untuk ekspansi)

Klik **Done** dan konfirmasi dengan **Continue** saat muncul peringatan destructive action.

*\[Screenshot: Ringkasan Storage Configuration\]*

---

### **10\. Konfigurasi SSH Server — Jangan Sampai Terlewat\!**

Ini bagian yang **wajib diperhatikan** bagi siapa pun yang belajar DevOps. Di halaman **SSH Configuration**, aktifkan **Install OpenSSH server** dengan menekan tombol Spasi sampai muncul tanda **\[X\]**.

SSH adalah protokol utama untuk mengakses dan mengelola server dari jarak jauh. Tanpa SSH, kamu harus selalu buka VM secara langsung — yang sangat tidak efisien dalam workflow DevOps nyata.

*\[Screenshot: SSH Configuration — OpenSSH diaktifkan\]*

### **11\. Featured Server Snaps — Skip Semua**

Installer menawarkan berbagai paket snap populer seperti microk8s, Docker, Nextcloud, dan Prometheus. Untuk instalasi awal, skip semua dengan langsung klik **Done**. Paket-paket ini bisa diinstall kapan saja setelah sistem berjalan.

*\[Screenshot: Featured Server Snaps — semua di-skip\]*

---

### **12\. Proses Instalasi Berlangsung**

Setelah semua konfigurasi selesai, installer akan mulai bekerja secara otomatis. Kamu bisa melihat log real-time dari proses yang sedang berjalan: konfigurasi partisi, ekstraksi sistem operasi, instalasi kernel, konfigurasi bootloader GRUB, dan finalisasi sistem.

*\[Screenshot: Log proses instalasi\]*

Proses ini bisa memakan waktu **10–30 menit** tergantung spesifikasi laptop. Santai saja, buat kopi dulu ☕

*\[Screenshot: Proses instalasi lanjutan\]*

---

### **13\. Reboot dan Login Pertama**

Setelah instalasi selesai, VM akan melakukan reboot otomatis dan menampilkan prompt login Ubuntu Server. Masukkan username dan password yang sudah dikonfigurasi sebelumnya.

Jika berhasil, kamu akan disambut dengan tampilan seperti ini:

Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-100-generic x86\_64)

System load:  0.42       Processes:        110  
Usage of /:   44.9%      Users logged in:  0  
Memory usage: 9%         IPv4 address:     10.0.2.15

ndrozzz@ubuntu-server:\~$

*\[Screenshot: Tampilan login berhasil ke Ubuntu Server\]*

Prompt `ndrozzz@ubuntu-server:~$` yang muncul menandakan bahwa instalasi **berhasil sempurna** dan Ubuntu Server siap digunakan\! 🎉

---

## **Kesimpulan**

Instalasi Ubuntu Server di VirtualBox memang terlihat panjang kalau dilihat dari jumlah langkahnya — tapi sebenarnya sebagian besar hanya berupa konfigurasi yang tinggal dikonfirmasi. Intinya hanya ada beberapa hal krusial yang perlu diperhatikan:

1. **Centang Skip Unattended Installation** saat membuat VM agar bisa set password sendiri  
2. **Aktifkan OpenSSH Server** — ini komponen wajib untuk DevOps  
3. **Jangan panik** saat melihat error grafis vmwgfx — itu normal  
4. **Sabar** saat proses instalasi berlangsung — butuh waktu

Ubuntu Server yang sudah terinstall ini selanjutnya akan menjadi fondasi untuk praktikum DevOps berikutnya: mulai dari konfigurasi layanan, deployment aplikasi, hingga integrasi dengan GitHub sebagai platform version control.

---

*Artikel ini adalah bagian dari seri dokumentasi praktikum DevOps. Artikel berikutnya akan membahas cara membuat repository di GitHub dan menghubungkannya dengan project lokal.*

*Repository project tersedia di: [github.com/ndrozzz/dashboard](https://github.com/ndrozzz/dashboard)*

https://medium.com/@88032024003/cara-install-ubuntu-server-24-04-lts-di-virtualbox-dari-nol-panduan-lengkap-untuk-pemula-devops-95b22cbc8ac8