# 🚀 Hướng Dẫn Cài Đặt Microsoft SQL Server 2019/2022 + Kích Hoạt Tài Khoản `sa`

## ✅ 1. Tải SQL Server

| Phiên bản | Link tải | Gợi ý lựa chọn |
|-----------|----------|----------------|
| SQL Server 2019 | https://www.microsoft.com/en-us/sql-server/sql-server-2019 | Chọn **Developer** (đầy đủ) hoặc **Express** (nhẹ) |
| SQL Server 2022 | https://www.microsoft.com/en-us/sql-server/sql-server-downloads | Tương tự |

> Nếu mới dùng lần đầu 👉 **nên chọn `Basic` khi cài đặt**.

---

## ✅ 2. Cài SQL Server Management Studio (SSMS)

SSMS dùng để quản lý và viết truy vấn SQL.

👉 https://aka.ms/ssmsfullsetup

Mở SSMS → Đăng nhập:

| Mục | Giá trị |
|------|---------|
| Server type | Database Engine |
| Server name | `(local)` hoặc `localhost` |
| Authentication | Windows Authentication |

Chạy thử:

```sql
SELECT @@VERSION;
```

---

## 🔐 3. Kích Hoạt Tài Khoản `sa` Để Đăng Nhập Bằng Mật Khẩu

### Bước 1: Cho phép đăng nhập bằng mật khẩu (SQL Authentication)

1. SSMS → Connect bằng *Windows Authentication*  
2. Chuột phải vào **Server → Properties → Security**  
3. Chọn **SQL Server and Windows Authentication mode**  
4. **Restart** SQL Server trong *SQL Server Configuration Manager*

### Bước 2: Bật tài khoản `sa`

1. SSMS → *Security → Logins*  
2. Chuột phải `sa` → **Properties**  
3. **General:** đặt mật khẩu mới  
4. **Status:** chọn **Login: Enabled**

### Bước 3: Đăng nhập bằng `sa`

| Mục | Giá trị |
|------|---------|
| Authentication | SQL Server Authentication |
| Login | `sa` |
| Password | (mật khẩu đã đặt) |

> Nếu gặp lỗi SSL → nhấn **Options >> → Connection Properties → Tick `Trust server certificate`**

---

## ⚙️ Yêu Cầu Hệ Thống

| Thành phần | Yêu cầu |
|------------|---------|
| Hệ điều hành | Windows 10/11 hoặc Server 2016+ |
| RAM | Tối thiểu 4GB (khuyên dùng 8GB) |
| Ổ cứng trống | ≥ 10GB |

---

🎉 **Hoàn tất! Bạn đã cài SQL Server và đăng nhập bằng tài khoản `sa` thành công.**
