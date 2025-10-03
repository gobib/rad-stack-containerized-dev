
# Instalasi Oracle APEX Berbasis Kontainer

Dokumen ini menjelaskan langkah-langkah lengkap untuk menginstal dan menjalankan **Oracle APEX (Application Express)** menggunakan Docker Compose. Instalasi ini mencakup:

- **Oracle Database Free** sebagai basis data
- **Oracle REST Data Services (ORDS)** sebagai gateway REST
- **Oracle APEX** yang diinstal secara manual dari file unduhan resmi

## Struktur Proyek Akhir

Setelah mengikuti panduan ini, struktur direktori proyek Anda harus seperti berikut:

```
.
├── README.md                ← Dokumen ini
├── docker-compose.yml       ← Konfigurasi Docker Compose
└── /apex                    ← Folder berisi file APEX hasil unduhan (harus dibuat manual)
```

> ⚠️ **Catatan Penting**:  
> Folder `/apex` **tidak disediakan otomatis** — Anda harus mengunduh dan menempatkannya sendiri sebelum menjalankan Docker.

---

## Prasyarat

Sebelum memulai, pastikan sistem Anda telah memenuhi prasyarat berikut:

- [Docker](https://www.docker.com/) terinstal (versi ≥ 20.10)
- [Docker Compose](https://docs.docker.com/compose/) terinstal (versi ≥ 2.0)
- Koneksi internet yang stabil
- Ruang disk minimal **8 GB**

---

## Langkah 0: Unduh Oracle APEX

1. Buka halaman unduhan resmi Oracle APEX:  
   👉 [https://www.oracle.com/tools/downloads/apex-downloads/](https://www.oracle.com/tools/downloads/apex-downloads/)

2. Unduh versi terbaru (misalnya **Oracle APEX 24.1**) dalam format `.zip`.

3. Ekstrak file ZIP tersebut. Hasil ekstraksi akan berupa folder bernama seperti `apex_24.1`.

4. **Ubah nama folder tersebut menjadi `apex`** (tanpa versi atau tambahan lain).

   Contoh di terminal (Linux/macOS):
   ```bash
   unzip apex_24.1.zip
   mv apex_24.1 apex
   ```

5. Pindahkan folder `apex` ke dalam direktori proyek Anda, sehingga strukturnya menjadi:

   ```
   ./apex/          ← berisi file seperti apexins.sql, apxrtins.sql, images/, dll.
   ./docker-compose.yml
   ./README.md
   ```

> ✅ Pastikan folder `apex` berada **di level yang sama** dengan `docker-compose.yml`.

---

## Langkah 1: Jalankan Stack Docker

Di direktori utama proyek (tempat file `docker-compose.yml` berada), jalankan:

```bash
docker compose up -d
```

Perintah ini akan:
- Menarik image Docker dari `container-registry.oracle.com`
- Menjalankan container database (`oracle-db`) dan ORDS (`oracle-ords`)
- Memetakan folder `./apex` ke dalam container ORDS agar APEX bisa diinstal

### Tunggu Hingga Siap

Proses inisialisasi bisa memakan waktu **5–15 menit**.

#### Database siap jika muncul:
```
#########################
DATABASE IS READY TO USE!
#########################
```
Cek dengan:
```bash
docker logs -f oracle-db
```

#### ORDS siap jika muncul log seperti:
```
INFO        CursorMonitor 1
INFO        RequestMonitor 1
INFO        WatchdogMonitor 1
INFO        TransactionMonitor 1
INFO        AccessLogMonitor 1 0
```
Cek dengan:
```bash
docker logs -f oracle-ords
```

> ✅ Setelah kedua layanan siap, lanjut ke langkah berikutnya.

---

## Langkah 2: Verifikasi atau Buat Pengguna APEX `ADMIN`

Meskipun `docker-compose.yml` mencoba membuat pengguna `ADMIN` otomatis, proses ini **tidak selalu berhasil** tergantung versi APEX. Maka, verifikasi secara manual.

### Akses SQL*Plus di Container Database

```bash
docker exec -it oracle-db sqlplus sys/MySecurePass123@FREEPDB1 as sysdba
```

### Periksa Keberadaan Pengguna `ADMIN`

Jalankan di SQL*Plus:
```sql
ALTER SESSION SET CONTAINER = FREEPDB1;

SELECT user_name, workspace_name 
FROM apex_workspace_apex_users 
WHERE user_name = 'ADMIN';
```

- Jika **ada hasil**, lanjut ke Langkah 3.
- Jika **tidak ada**, buat pengguna dengan:

```sql
BEGIN
  APEX_UTIL.SET_SECURITY_GROUP_ID(10);
  APEX_UTIL.CREATE_USER(
    p_user_name       => 'ADMIN',
    p_email_address   => 'admin@example.com',
    p_web_password    => 'MySecurePass123',
    p_developer_privs => 'ADMIN:CREATE:DATA_LOADER:EDIT:HELP:MONITOR:SQL'
  );
END;
/

COMMIT;
```

Lalu verifikasi kembali:
```sql
SELECT user_name, workspace_name 
FROM apex_workspace_apex_users 
WHERE user_name = 'ADMIN';
```

> 🔐 **Untuk produksi**: Ganti password dan email default dengan nilai yang aman.

Keluar dari SQL*Plus:
```sql
EXIT;
```

---

## Langkah 3: Akses Oracle APEX via Browser

Buka browser dan kunjungi:

http://localhost:8080/ords/apex

### Login Pertama Kali

Gunakan:
- **Workspace**: `internal`
- **Username**: `ADMIN`
- **Password**: `MySecurePass123`

> 🔄 Sistem akan meminta Anda **mengganti password** saat login pertama kali. Ikuti petunjuknya.

Setelah itu, Anda akan masuk ke antarmuka pengembangan Oracle APEX.

---

## Troubleshooting Umum

| Masalah | Solusi |
|--------|--------|
| Halaman APEX error 404 atau "Not Found" | Pastikan folder `./apex` berisi file APEX yang valid dan berada di lokasi yang benar. |
| ORDS gagal start atau loop restart | Cek apakah folder `./apex` benar-benar ada dan tidak kosong. |
| Tidak bisa login meski `ADMIN` ada | Pastikan Anda login ke workspace `internal`, bukan ke workspace kustom. |
| Database tidak pernah siap | Tunggu lebih lama (hingga 20 menit), atau cek log error dengan `docker logs oracle-db`. |

---

## Membersihkan Lingkungan

Untuk menghapus semua container dan data:

```bash
docker compose down -v
```

> ⚠️ Opsi `-v` menghapus **semua data persisten**, termasuk database dan konfigurasi ORDS.

---

## Catatan Lisensi & Dukungan

Menurut [Oracle APEX Downloads](https://www.oracle.com/tools/downloads/apex-downloads/):

> _"APEX 24.1 can be used with Oracle Database 23ai Free – Developer Release, but is supported only through the Oracle Database Free Forum, and not through Oracle Support Services."_

Artinya:
- Penggunaan dengan **Oracle Database Free** (seperti dalam panduan ini) **diperbolehkan**.
- Namun, dukungan resmi hanya tersedia melalui **forum komunitas**, bukan layanan dukungan Oracle berbayar.