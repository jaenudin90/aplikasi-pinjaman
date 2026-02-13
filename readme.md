# PT XYZ - Loan Mobile Apps System Design

# Overview
Dokumen ini berisi perancangan arsitektur, database, API, dan screen behavior untuk aplikasi pinjaman online PT XYZ.

# Objective
Mendesain sistem mobile loan application yang mengedepankan:
- Secure
- Scalable
- Maintainable
- Production-ready

# High Level Features
- User Registration + KYC
- Login (Password + Biometric)
- Loan Application (max 12 juta, max tenor 12 bulan)
- Loan Approval / Rejection
- Installment Tracking
- Notification (Email & SMS/WA)

# Business Rules
- Maksimal pinjaman Rp 12.000.000
- Maksimal tenor 12 bulan
- User tidak dapat memiliki lebih dari 1 loan ACTIVE/PENDING
- Loan harus lunas sebelum apply kembali

# Document Structure
- Architecture
- Screen Flow
- ERD
- API Design
- Sequence Diagram
- Screen Behavior
- Design Decisions
