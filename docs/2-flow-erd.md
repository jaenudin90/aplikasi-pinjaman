
======= Screen Flow ======= 

Alur layar harus intuitif agar user tidak bingung :

# 1. Onboarding
    - Welcome screen
    - Penjelasan limit & bunga
    - Tombol "Mulai"

# 2. Registration
    - Input Email & Phone
    - OTP Verification
    - Buat Password
    - Isi Data Diri (Nama,NIK,Tanggal lahir,Alamat)
    - Upload KTP
    - Selfie Verification
    - KYC Processing Screen

# 3. Login
    - Password
    - Biometric (jika sudah login sebelumnya)
    - Refresh token mechanism

# 4. Dashboard, menampilkan:
    - Status KYC
    - Loan aktif (jika ada)
    - Total sisa hutang
    - Tagihan berikutnya
    - Tombol "Ajukan Pinjaman"

# 5. Loan Application, flow :
    - Input Amount
    - Pilih Tenor
    - Simulasi bunga
    - Review summary
    Jika user masih punya loan aktif, tombol "Ajukan Pinjaman" disable dan muncul hover, "Lunasi pinjaman sebelumnya terlebih dahulu"

# 6. Loan Review Screen
    Status:
        - Pending
        - Approved
        - Rejected
    Jika approved: 
    - Generate installment schedule
    - Notifikasi Email/SMS

# 7. Loan Detail Screen, menampilkan:
    - Total hutang
    - Jadwal cicilan
    - Status tiap installment
    - Tombol Bayar

# 8. Payment Screen
    - Pilih metode pembayaran
    - Konfirmasi
    - Success screen
 

======== Entity Relationship Diagram (ERD) ========

![ERD](images/ERD.png)


