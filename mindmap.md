# CƠ SỞ DỮ LIỆU SQL

## 1. Kiến thức học
### Kiểu dữ liệu (Data Types)
- Số
  - INT
  - DECIMAL
  - FLOAT
- Chuỗi
  - CHAR
  - VARCHAR
  - NVARCHAR
- Thời gian
  - DATE
  - DATETIME

### Ràng buộc (Constraints)
- PRIMARY KEY
- NOT NULL
- UNIQUE
- CHECK
- FOREIGN KEY

### DDL (Data Definition Language)
- CREATE
- ALTER
- DROP

---

## 2. Mục tiêu học
- Tối ưu bộ nhớ
  - Chọn đúng kiểu dữ liệu
- Đảm bảo tính logic
  - Tránh nhập sai dữ liệu
- Duy trì sự nhất quán
  - Liên kết bảng bằng khóa ngoại
- Quản lý hệ thống
  - Thay đổi cấu trúc không lỗi

---

## 3. Tóm tắt kiến thức

### Nhóm kiểu dữ liệu
- INT → số nguyên
- DECIMAL → số chính xác (tiền)
- FLOAT → số xấp xỉ
- CHAR → cố định
- VARCHAR → linh hoạt
- NVARCHAR → hỗ trợ Unicode (TV)
- DATE → ngày
- DATETIME → ngày + giờ

### Constraints (Bảo vệ dữ liệu)
- PRIMARY KEY → duy nhất
- NOT NULL → bắt buộc nhập
- UNIQUE → không trùng
- CHECK → điều kiện logic
- FOREIGN KEY → liên kết bảng

### Lệnh DDL
- CREATE → tạo bảng
- ALTER → sửa bảng
- DROP → xóa bảng

---

## 4. Use Case (Thực tế: SẢN PHẨM)

### Bảng SẢN_PHẨM
- Mã sản phẩm
  - INT
  - PRIMARY KEY
- Tên sản phẩm
  - NVARCHAR
- Giá tiền
  - DECIMAL
- Trạng thái
  - DEFAULT 'Còn hàng'
- Danh mục
  - FOREIGN KEY → bảng Ngành hàng

---

## 5. Ý nghĩa tổng thể
- Tối ưu hiệu suất
- Bảo vệ dữ liệu
- Dễ mở rộng hệ thống
- Đảm bảo tính toàn vẹn