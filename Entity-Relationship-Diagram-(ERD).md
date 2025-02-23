Berikut adalah desain ERD dari FINDER:

![ERD (1)](https://github.com/user-attachments/assets/b19f76b7-b95d-4e44-9e8e-8137631f4727)

## Struktur Database
1. **Tabel Users**

Table users berfungsi untuk menyimpan data data user.

Attribute:
* user_id 
* name
* email
* password
* phone_number
* role
* created_at  
   
2. **Tabel missing_persons**

Tabel missing_persons berfungsi untuk menyimpan informasi tentang orang yang dilaporkan hilang.

Attribute:
* missing_id
* full_name
* age
* gender
* height
* weight
* last_seen_location
* last_seen_date
* photo_url
* status
* created_at

3. **Tabel reports**

Tabel reports berfungsi untuk menyimpan laporan orang hilang yang dibuat oleh user.

Attribute:
* report_id
* user_id
* missing_id
* description
* report_date
* status

4. **Tabel found_persons**

Tabel found_persons berfungsi untuk menyimpan data orang yang ditemukan tetapi belum teridentifikasi.

Attribute:
* found_id
* found_location
* found_date
* photo_url
* description
* status
* created_at

5. **Tabel claims**

Tabel claims berfungsi untuk menyimpan klaim dari user yang merasa mengenali orang yang ditemukan.

Attribute:
* claim_id
* user_id
* found_id
* relationship
* status
* created_at

6. **Tabel notifications**

Tabel notifications berfungsi untuk menyimpan data notifikasi yang dikirimkan kepada user terkait laporan dan klaim.

Attribute:
* notification_id	
* user_id	
* message
* is_read
* created_at


## Relasi Antar Tabel pada Database
### 1. Relasi antara users dan reports (1:N)

* Deskripsi: Seorang pengguna dapat membuat lebih dari satu laporan orang hilang.
* Detail Relasi:
    * Setiap baris di tabel users dapat terhubung dengan beberapa baris di tabel reports.
    * Kolom user_id pada tabel reports adalah foreign key yang mengacu pada kolom user_id di tabel users.

### 2. Relasi antara missing_persons dan reports (1:N)

* Deskripsi: Setiap data orang hilang dapat memiliki beberapa laporan yang terhubung, karena lebih dari satu pengguna mungkin melaporkan orang yang sama.
* Detail Relasi:
    * Setiap baris di tabel missing_persons dapat terhubung dengan beberapa baris di tabel reports.
    * Kolom missing_id pada tabel reports adalah foreign key yang mengacu pada kolom missing_id di tabel missing_persons.

### 3. Relasi antara found_persons dan claims (1:N)

* Deskripsi: Setiap data orang yang ditemukan dapat memiliki beberapa klaim dari pengguna yang mengidentifikasi orang tersebut.
* Detail Relasi:
    * Setiap baris di tabel found_persons dapat terhubung dengan beberapa baris di tabel claims.
    * Kolom found_id pada tabel claims adalah foreign key yang mengacu pada kolom found_id di tabel found_persons.

### 4. Relasi antara users dan claims (1:N)

* Deskripsi: Seorang pengguna dapat mengajukan lebih dari satu klaim terkait orang yang ditemukan.
* Detail Relasi:
    * Setiap baris di tabel users dapat terhubung dengan beberapa baris di tabel claims.
    * Kolom user_id pada tabel claims adalah foreign key yang mengacu pada kolom user_id di tabel users.

### 5. Relasi antara users dan notifications (1:N)

* Deskripsi: Setiap pengguna dapat menerima beberapa notifikasi terkait laporan atau klaim mereka.
* Detail Relasi:
    * Setiap baris di tabel users dapat terhubung dengan beberapa baris di tabel notifications.
    * Kolom user_id pada tabel notifications adalah foreign key yang mengacu pada kolom user_id di tabel users.

### 6. Relasi antar tabel pendukung

* Relasi reports dengan missing_persons dan users:
    * Menghubungkan pengguna yang melapor dengan data orang hilang.
* Relasi claims dengan found_persons dan users:
    * Menghubungkan klaim pengguna dengan data orang yang ditemukan.