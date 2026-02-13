
======= Flowchart Detail Design API ======= 

# 1. Authentication Flow – Register

![REGISTER](images/register.png)

- Validasi email & phone unik
- Password tidak disimpan plain text
- Return HTTP 409 jika duplikat

# 2. Authentication Flow – Login

![LOGIN](images/login.png)

Security Points :
- Password compare via Argon2 verify
- JWT signed with secret/private key
- Access token expiry 15 minutes

# 3. Apply Loan Flow

![LOAN](images/loan-flow.png)

Business Enforcement :
- Hanya 1 loan aktif
- Hard limit amount & tenor
- Installment dibuat otomatis

# 4. Get Loan Detail Flow

![LOAN DETAIL](images/loan-detail.png)

Security Layer :
- User tidak boleh lihat loan orang lain

# 5. Payment Flow

![PAYMENT](images/payment-flow.png)

Important Rule :
- Satu installment hanya boleh punya satu payment SUCCESS
- Double payment ditolak

# 6. Admin Loan Approval Flow

![ADMIN LOAN APPROVAL](images/admin-loan-approve.png)

Status Transition Validation :
- User apply → PENDING
- Admin review → APPROVED / REJECTED
- Jika approved → loan becomes ACTIVE
- Installment start counting

# 7. API Gateway Validation Flow

![API GATEWAY VALIDATION](images/api-gateway-val.png)

Perimeter Security
