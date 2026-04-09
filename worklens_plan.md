# WorkLens --

# 📄 Implementation Plan — Company Review Platform (Revised: Guest Input + Super Admin)

---

## 1. 📌 Updated Concept

Platform sekarang mendukung:

- **Guest (tanpa login)** bisa submit review (limited)
- **User login** bisa submit lebih fleksibel
- **Admin & Super Admin** untuk kontrol penuh

---

## 2. ⚠️ Important Note (Teknis Realistis)

> ❗ **MAC Address TIDAK bisa diambil dari browser (web biasa)**

Karena alasan keamanan browser, kamu **tidak bisa mendeteksi MAC address user secara langsung**.

### ✅ Solusi Alternatif (Recommended)

Gunakan kombinasi:

- IP Address
- Device Fingerprint (browser + device info)
- Cookie / Local Storage

👉 Kita anggap sebagai:

```bash
device_id
```

---

## 3. 🧠 User Roles

### 👤 Guest (Tanpa Login)

- Bisa submit review
- Limit: **1 review per company**
- Tidak bisa edit/hapus
- Data ditandai sebagai `anonymous`

---

### 👤 User (Login)

- Bisa submit multiple review (1 per company)
- Bisa edit review
- Bisa delete review (optional)

---

### 🧑‍💼 Admin

- Approve / reject review
- Manage companies
- Manage users

---

### 👑 Super Admin (SPECIAL ACCESS)

Hak penuh:

- Semua akses admin
- Manage admin
- Force delete data
- Bypass semua limit
- Access audit log

---

## 4. 🗂️ Updated Database Structure

### users

```id="1z0g3m"
id: string
name: string
email: string
role: "user" | "admin" | "super_admin"
created_at: timestamp
```

---

### guest_devices

```id="p9x8lv"
id: string
device_id: string
ip_address: string
created_at: timestamp
```

---

### reviews (UPDATED)

```id="qwe91x"
id: string
user_id: string | null
device_id: string | null
company_id: string

is_anonymous: boolean

rating_overall: number
rating_salary: number
rating_environment: number
rating_wlb: number

comment: string

status: "pending" | "approved" | "rejected"

created_at: timestamp
```

---

## 5. 🔐 Guest Detection Logic

### Generate device_id

Saat user pertama kali masuk:

1. Generate unique ID (UUID)
2. Simpan ke:
   - LocalStorage
   - Cookie

---

### Flow Submit Review (Guest)

```id="zxv72k"
IF device_id sudah pernah review company
    → BLOCK (tidak bisa submit lagi)
ELSE
    → allow submit
    → simpan device_id ke database
```

---

## 6. 🔄 Updated User Flow

### 👤 Guest Flow

1. Buka website
2. Cari perusahaan
3. Klik detail
4. Klik "Tulis Review"
5. Isi form
6. Submit
7. Status → pending
8. Tidak bisa edit lagi

---

### 🔐 User Flow (Login)

1. Login
2. Submit review
3. Bisa edit/update review
4. History tersimpan

---

## 7. 🧑‍💼 Admin Flow (Updated)

### Review Moderation

- Lihat:
  - Guest review
  - User review

- Approve / Reject

---

### Flagging System

- Review bisa di-report user lain
- Masuk ke moderation queue

---

## 8. 👑 Super Admin Flow

### Special Features

- Manage admin
- View audit log
- Force delete:
  - review
  - company
  - user

- Override restriction:
  - bisa submit tanpa limit

- System config (optional)

---

## 9. 🔌 Updated API Endpoint

### Guest

```id="fgh56j"
POST /api/guest/review
```

---

### Review Validation

```id="nbv88k"
POST /api/reviews/check-device
```

---

### Super Admin

```id="plm33d"
GET /api/admins
POST /api/admins
DELETE /api/admins/{id}

GET /api/audit-log
```

---

## 10. 🛡️ Anti-Spam Strategy

### Guest Protection

- Limit 1 review per company per device
- IP logging
- Optional:
  - reCAPTCHA

---

### Advanced Protection (Optional)

- Fingerprint library:
  - FingerprintJS

- Rate limit API

---

## 11. 📊 Business Logic Update

### Rule Matrix

| Type  | Limit Review | Edit | Delete |
| ----- | ------------ | ---- | ------ |
| Guest | 1/company    | ❌   | ❌     |
| User  | 1/company    | ✅   | ✅     |
| Admin | ∞            | ✅   | ✅     |
| Super | ∞ (override) | ✅   | ✅     |

---

## 12. ⚠️ Security Concern

### ❗ Guest Abuse Possible

Walaupun ada device tracking:

- User bisa:
  - clear cookie
  - ganti browser
  - pakai VPN

👉 Solusi:

- Combine:
  - device_id
  - IP
  - behavior tracking

---

## 13. 🚀 Development Update Plan

### Phase 1 (MVP Updated)

- Guest review system
- Device tracking
- Admin moderation

---

### Phase 2

- Login system
- Profile
- Review edit

---

### Phase 3

- Super admin panel
- Audit log
- Advanced anti-spam

---

## 14. 📌 UX Recommendation

### Guest Experience

- Tidak langsung dipaksa login
- Tapi setelah submit:
  → Suggest login:

  > "Buat akun untuk edit review kamu"

---

## 15. ✅ Updated Checklist

- [ ] Device ID system (LocalStorage)
- [ ] Guest review endpoint
- [ ] Review validation (anti duplicate)
- [ ] Admin moderation UI
- [ ] Super Admin system
- [ ] Audit log system
- [ ] Anti spam (reCAPTCHA optional)

---

## 16. 💡 Final Insight

Fitur guest ini bagus banget buat:

- meningkatkan jumlah review (low friction)
- mempercepat growth platform

Tapi:

- tetap harus dikontrol ketat biar gak jadi “toxic review platform”

---

**End of Document**
