
DETAIL DESIGN – SCREEN BEHAVIOR

1. # Onboarding Screen
Tujuan, Memberikan edukasi awal mengenai produk sebelum user registrasi.

a. Komponen UI
    - Welcome banner
    - Penjelasan limit & bunga
    - Tombol "Mulai"

b. Behavior
    - Saat user membuka aplikasi pertama kali → tampil onboarding.
    - Swipeable info screen (opsional).
    - Tombol Mulai: Navigasi ke Registration Screen.
    - Jika user sudah pernah login → skip onboarding.

2. # Registration Flow
2.1 Input Email & Phone
    a. Validasi
    - Email format valid
    - Phone number numeric & min length 10 digit
    - Cek email/phone belum terdaftar (API validation)

    b. Behavior
    - Tombol "Lanjut" disabled jika field kosong
    - Jika valid → kirim OTP

2.2 OTP Verification
    a. Behavior
    - Input 6 digit OTP
    - Countdown 60 detik
    - Tombol "Kirim ulang OTP" aktif setelah countdown habis
    - Maksimal 3x percobaan

    b. Error Handling
    - OTP salah → tampil error
    - OTP expired → minta kirim ulang

2.3 Buat Password
    a. Rules
    - Minimal 8 karakter
    - Kombinasi huruf & angka

    b. Behavior
    - Show/hide password toggle
    - Validasi real-time

2.4 Isi Data Diri
    a. Field:
    - Nama lengkap
    - NIK (16 digit, numeric)
    - Tanggal lahir (date picker)
    - Alamat

    b. Validasi:
    - Semua field mandatory
    - Format NIK valid

2.5 Upload KTP
    a. Behavior
    - Akses kamera / galeri
    - Auto capture detection
    - Preview sebelum submit

    b. Error
    - Gambar blur → tampil notifikasi

2.6 Selfie Verification
    - Face match dengan KTP
    - Liveness detection (blink / move head)
    - Jika gagal → retry max 3x

2.7 KYC Processing Screen
    a. Behavior
    Show loading / progress

    b. Status:
    - Pending review
    - Approved
    - Rejected, jika rejected → tampil alasan & tombol perbaiki data

3. # Login Screen
a. Input
    - Email/Phone
    - Password

b. Behavior
    - Jika salah 3x → temporary lock 5 menit
    - Jika sebelumnya aktif biometric → tampil opsi FaceID/Fingerprint
    - Token disimpan securely
    - Implement refresh token mechanism
    - Jika token expired → auto refresh
    - Jika refresh gagal → redirect ke login

# 4. Dashboard Screen
a. Menampilkan
    - Status KYC
    - Loan aktif
    - Total sisa hutang
    - Tagihan berikutnya
    - Tombol "Ajukan Pinjaman"

a. Behavior
    Jika:
    - KYC Pending → tombol Ajukan disabled
    - Loan aktif → tombol Ajukan disabled + tooltip:
        "Lunasi pinjaman sebelumnya terlebih dahulu"

b. State
    - Empty state (belum pernah pinjam)
    - Active loan state
    - Overdue state

# 5. Loan Application Screen
a. Input
    - Amount
    - Tenor

b. Validasi
    - Amount min & max sesuai credit limit
    - Tenor wajib dipilih

c. Simulasi, auto calculate:
    - Total hutang
    - Cicilan per bulan
    - Total bunga

d. Tombol Ajukan
    Enabled jika:
    - Data valid
    - Tidak ada loan aktif

    On Click:
    - Loading
    - POST /loans
    - Redirect ke Loan Review Screen

# 6. Loan Review Screen
a. Status :
    - Pending
    - Approved
    - Rejected

b. Behavior
    Pending: 
    - Show estimasi waktu review

    Approved :
    - Generate installment schedule
    - Notifikasi email/SMS ke user

    Rejected :
    - Tampilkan alasan
    - Tombol "Ajukan Ulang"

# 7. Loan Detail Screen
a. Menampilkan
    - Total hutang
    - Jadwal cicilan
    - Status tiap installment:
        UNPAID
        PAID
        OVERDUE

b. Behavior
    - Installment UNPAID → tombol "Bayar" aktif
    - Installment PAID → tombol disabled

# 8. Payment Screen
a. Flow
    - Pilih metode pembayaran
    - Konfirmasi nominal
    - Redirect ke payment gateway (jika ada)

b. Behavior
    - Prevent double click (disable tombol saat loading)
    - Gunakan idempotency key

c. Setelah Payment
    Success
    - Update status installment = PAID
    - Tampilkan Success Screen
    - Redirect ke Loan Detail

    Failed  
    - Tampilkan alasan
    - Tombol "Coba Lagi"

# 9. Global Behavior (Cross-Screen)
a. Loading State, semua API call harus memiliki:
    - Loading indicator
    - Timeout handling

b. Error Handling
    - Network error → tampil retry button
    - Server error → tampil generic error message

c. Security
    - JWT stored securely
    - Refresh token mechanism
    - Masking NIK
    - Auto logout jika token invalid