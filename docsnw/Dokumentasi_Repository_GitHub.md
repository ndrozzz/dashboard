# **Membuat Repository GitHub dan Push Project Pertamamu — Langkah Awal Menuju DevOps**

*Dokumentasi praktikum DevOps | Git \+ GitHub \+ Command Line*

---

Kalau di artikel sebelumnya kita sudah berhasil menyiapkan Ubuntu Server sebagai infrastruktur, sekarang saatnya kita bicara soal **version control** — salah satu pilar terpenting dalam praktik DevOps modern.

Di artikel ini saya akan dokumentasikan secara lengkap bagaimana proses membuat repository di GitHub, menginisialisasi Git di project lokal, dan melakukan push pertama ke remote repository. Semua langkah disertai screenshot nyata dari praktikum yang saya kerjakan, termasuk kendala yang saya temui di tengah jalan beserta cara mengatasinya.

---

## **Kenapa GitHub Jadi Bagian dari DevOps?**

Sebelum masuk ke langkah-langkahnya, penting untuk pahami dulu *kenapa* GitHub relevan dalam konteks DevOps.

Dalam workflow DevOps, seluruh kode, konfigurasi, bahkan dokumentasi infrastruktur disimpan dalam repository. Inilah yang disebut **"Everything as Code"** — prinsip bahwa segala sesuatu yang bisa diotomasi, harus tercatat dan bisa di-track perubahannya. GitHub menjadi jembatan antara tim developer, tim operations, dan pipeline CI/CD yang menghubungkan keduanya.

Singkatnya: **tidak ada DevOps tanpa version control yang solid.**

---

## **Tools yang Digunakan**

* **Git** — version control system yang berjalan di lokal  
* **GitHub** — platform hosting repository berbasis cloud  
* **Command Prompt (CMD)** — terminal di Windows untuk menjalankan perintah Git  
* **Project:** Dashboard (disimpan di `C:\xampp\htdocs\dashboard`)

---

## **Langkah-langkah Membuat Repository di GitHub**

### **1\. Buat Repository Baru di GitHub**

Langkah pertama dilakukan di sisi GitHub. Login ke akun GitHub kamu, lalu klik tombol **"+"** di pojok kanan atas dan pilih **New repository**.

Isi detail repository:

* **Repository name:** `dashboard`  
* **Visibility:** Public  
* **Initialize repository:** kosongkan semua (jangan add README dulu, biar kita push dari lokal)

Klik **Create repository**. GitHub akan menampilkan halaman **Quick Setup** yang berisi instruksi dan URL remote repository yang akan kita gunakan.

*\[Screenshot: Halaman Quick Setup repository dashboard yang baru dibuat di GitHub\]*

---

### **2\. Buka Terminal dan Masuk ke Direktori Project**

Buka Command Prompt (CMD) di Windows, lalu navigasikan ke direktori project menggunakan perintah:

cd C:\\xampp\\htdocs\\dashboard

Pastikan kamu sudah berada di direktori yang tepat sebelum menjalankan perintah Git apapun.

---

### **3\. Inisialisasi Repository Git Lokal**

Jalankan perintah berikut untuk menginisialisasi repository Git baru di direktori project:

git init

Jika berhasil, terminal akan menampilkan pesan:

Initialized empty Git repository in C:/xampp/htdocs/dashboard/.git/

Perintah ini membuat folder tersembunyi `.git` di dalam direktori project — folder inilah yang menjadi "otak" dari Git, tempat seluruh history perubahan kode disimpan.

### **4\. Tambahkan Semua File ke Staging Area**

Setelah repository diinisialisasi, tambahkan seluruh file project ke staging area dengan perintah:

git add .

Tanda titik (`.`) berarti "tambahkan semua file di direktori ini." Kamu mungkin akan melihat beberapa baris **warning** seperti ini:

warning: in the working copy of '404.html', LF will be replaced by CRLF

Jangan khawatir — warning ini hanya menginformasikan bahwa Git akan menyesuaikan format line ending antara Linux (LF) dan Windows (CRLF). Ini **tidak mempengaruhi isi file** sama sekali, dan proses tetap berjalan normal.

*\[Screenshot: Proses git init dan git add . di Command Prompt\]*

---

### **5\. Buat Commit Pertama**

Setelah semua file masuk ke staging area, saatnya membuat **commit** — snapshot pertama dari kondisi project saat ini:

git commit \-m "Initial commit"

Git akan memproses seluruh file dan menampilkan ringkasan perubahan. Dalam project ini, hasilnya cukup mengesankan:

\[master (root-commit) 1788422\] Initial commit  
 335 files changed, 77124 insertions(+)  
 create mode 100644 404.html  
 create mode 100644 de/faq.html  
 ...

Sebanyak **335 file** dengan total **77.124 baris kode** berhasil direkam dalam satu commit. Ini adalah snapshot lengkap dari keseluruhan project dashboard yang siap dikirim ke GitHub.

*\[Screenshot: Hasil git commit dengan 335 file tercatat\]*

---

### **6\. Hubungkan ke Remote Repository GitHub**

Sekarang kita hubungkan repository lokal dengan repository yang sudah dibuat di GitHub tadi. Salin URL repository dari halaman GitHub, lalu jalankan:

git remote add origin https://github.com/ndrozzz/dashboard.git

Perintah ini mendaftarkan repository GitHub sebagai **remote** dengan nama `origin` — nama standar yang digunakan untuk remote utama dalam konvensi Git.

Selanjutnya, ubah nama branch default menjadi `main` sesuai standar GitHub saat ini:

git branch \-M main

*\[Screenshot: Proses git remote add origin dan git branch \-M main\]*

---

### **7\. Push ke GitHub**

Ini adalah momen yang paling ditunggu — mengirim seluruh commit lokal ke GitHub:

git push \-u origin main

#### **Kendala yang Saya Temui**

Pada percobaan pertama, muncul error:

remote: Repository not found.  
fatal: repository 'https://github.com/ndrozzz/dashboard.git/' not found

Ini terjadi karena URL remote yang dimasukkan tidak sesuai dengan repository yang ada di GitHub. Setelah URL diperbaiki dan perintah push dijalankan ulang, proses berjalan lancar:

Enumerating objects: 375, done.  
Counting objects: 100% (375/375), done.  
Delta compression using up to 8 threads  
Compressing objects: 100% (370/370), done.  
Writing objects: 100% (375/375), 7.95 MiB | 2.83 MiB/s, done.  
Total 375 (delta 100), reused 0 (delta 0\)  
remote: Resolving deltas: 97/100

Sebanyak **375 objek** berhasil dikirim ke GitHub dengan kecepatan transfer **2.83 MiB/s**. Proses resolving deltas di sisi server memastikan integritas seluruh data yang diterima.

*\[Screenshot: Proses git push — pengiriman 375 objek ke remote repository\]*

---

### **8\. Verifikasi di GitHub**

Langkah terakhir adalah memastikan semua file benar-benar sudah terkirim. Buka browser dan kunjungi `https://github.com/ndrozzz/dashboard`.

*\[Screenshot: Repository dashboard di GitHub — semua file berhasil ter-push\]*

Seluruh struktur folder project sudah muncul dengan rapi di GitHub: direktori `de`, `docs`, `es`, `fr`, `hu`, `images`, `it`, dan folder-folder lainnya. Repository tercatat memiliki **1 branch aktif (main)** dengan **1 commit** bertajuk "Initial commit" — persis seperti yang kita buat tadi.

---

## **Rangkuman Perintah Git yang Digunakan**

Berikut rangkuman seluruh perintah yang dijalankan dari awal hingga akhir:

\# Masuk ke direktori project  
cd C:\\xampp\\htdocs\\dashboard

\# Inisialisasi Git  
git init

\# Tambahkan semua file  
git add .

\# Buat commit pertama  
git commit \-m "Initial commit"

\# Hubungkan ke remote GitHub  
git remote add origin https://github.com/ndrozzz/dashboard.git

\# Set nama branch ke main  
git branch \-M main

\# Push ke GitHub  
git push \-u origin main

Simpan perintah-perintah ini dengan baik — kamu akan menggunakannya lagi dan lagi dalam setiap project DevOps ke depannya.

---

## **Pelajaran dari Proses Ini**

Ada beberapa hal menarik yang bisa dipetik dari praktikum ini:

**Error itu bagian dari proses.** Error "Repository not found" yang muncul saat push pertama bukan sesuatu yang memalukan — justru ini pengalaman nyata yang akan membuat kamu lebih teliti dalam memeriksa URL remote di masa mendatang.

**Git adalah time machine.** Dengan setiap commit, kamu merekam kondisi project pada titik waktu tertentu. Kalau suatu saat ada yang rusak, kamu bisa kembali ke versi sebelumnya dengan mudah — inilah kenapa version control menjadi fondasi dari praktik DevOps yang sehat.

**Public repository berarti terbuka untuk semua.** Pastikan tidak menyimpan informasi sensitif seperti password, API key, atau kredensial database di dalam file yang di-push ke public repository. Gunakan file `.env` dan tambahkan ke `.gitignore`.

---

## **Kesimpulan**

Membuat repository di GitHub dan melakukan push pertama adalah ritual yang akan kamu ulangi di hampir setiap project DevOps. Prosesnya memang terasa panjang di awal, tapi setelah beberapa kali melakukannya, perintah-perintah Git ini akan terasa seperti kebiasaan sehari-hari.

Repository `github.com/ndrozzz/dashboard` yang sudah terbuat ini selanjutnya dapat diintegrasikan dengan pipeline CI/CD, dihubungkan ke Ubuntu Server yang sudah kita siapkan sebelumnya, dan menjadi pusat kolaborasi tim dalam pengembangan project ke depannya.

---

*Artikel ini adalah bagian dari seri dokumentasi praktikum DevOps.* *Artikel sebelumnya: \[Cara Install Ubuntu Server 24.04 LTS di VirtualBox dari Nol\]* *Artikel berikutnya: Mengenal DevOps — Sejarah, Arsitektur, dan Mengapa Setiap Developer Perlu Tahu*

*Repository project: [github.com/ndrozzz/dashboard](https://github.com/ndrozzz/dashboard)*

https://medium.com/@gsxlelehitam/membuat-repository-github-dan-push-project-pertamamu-langkah-awal-menuju-devops-be930fec10a3