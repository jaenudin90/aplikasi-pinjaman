Sistem menggunakan pendekatan service-oriented architecture dengan API Gateway sebagai entry point.

![design architecture](images/design-architecture.JPG)


# 1. Mobile Application
    - Flutter / React Native : karena cross-platform (android + iOS).
    - Secure token storage : part paling penting untuk JWT jangan disimpan di AsyncStorage/SharedPreferences karena kalau HP di-root atau kena malware, token bisa dicuri. lebih baik disimpan di keychain/keystore.
    - Biometric authentication : digunakan untuk mempermudah user login dengan cepat, approval transaksi atau sebagai konfirmasi pinjaman. 

# 2. API Gateway
    - Authentication validation : validasi JWT signature, cek expiry.
    - Rate limiting : login di buat maksimal 3x attemp/menit jika gagal ke block.
    - Logging : semua aktivitas yang terjadi di sistem harus tercatat. 

# 3. Auth Service
    - Register : validasi KYC, email / OTP verification, strong password policy.
    - Login : password verify (Argon2 verify).
    - JWT issuance : user_id, role, issued_at, expiry.

# 4. Loan Service
    - Loan application : amount, tenor, income, dokumen
    - Loan approval logic : harus pisah dengan controller karena susah di maintain. tambahkan credit scoring algorithm.
    - Installment generation : Generate installment schedule, Simpan due date, Simpan interest calculation.

# 5. Database
    - PostgreSQL (ACID compliant)
        a. Atomicity → transaksi tidak boleh setengah jalan.
        b. Consistency → saldo tidak boleh minus.
        c. Isolation → tidak boleh race condition.
        d. Durability → data tidak hilang.
    - Redis (caching/session) : mempercepat proses tapi jangan menyimpan transaksi di sini.

# 6. Security Considerations : 
    - TLS enforced
    - Password hashed
    - JWT expiry
    - Rate limiting
    - Audit logging