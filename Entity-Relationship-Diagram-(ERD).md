Berikut adalah desain ERD dari FINDER:

![ERD (1)](https://github.com/user-attachments/assets/b19f76b7-b95d-4e44-9e8e-8137631f4727)

Berikut adalah struktur database sistem:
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
