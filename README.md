# Website đặt phòng khách sạn - Nhóm 4

Phần cơ sở dữ liệu và backend REST API cho website đặt phòng khách sạn: tìm phòng, đặt phòng, thanh toán (mô phỏng), đánh giá và quản trị.

**Công nghệ:** Node.js, Express 5, MySQL/MariaDB (XAMPP), JWT, bcryptjs.

## Cài đặt

Yêu cầu: Node.js 18 trở lên và XAMPP.

1. Bật Apache và MySQL trong XAMPP.
2. Mở `http://localhost/phpmyadmin`, chọn **Import**, chọn `database.sql`. CSDL `dat_phong_khach_san` được tạo tự động.
   > Import lại sẽ xóa dữ liệu cũ.
3. Vào thư mục `backend`, đổi tên `env.example` thành `.env` và thay `JWT_SECRET` bằng chuỗi bí mật của bạn.
4. Chạy:
   ```bash
   npm install
   npm start
   ```
5. Server chạy tại `http://localhost:3000`. Thử nhanh: `http://localhost:3000/api/rooms`

## Tài khoản mẫu

Mật khẩu chung: `123456`

| Vai trò | Email |
|---|---|
| Quản trị | admin@hotel.com |
| Khách hàng | lan@example.com |

## Cấu trúc thư mục

```
database.sql
backend/
  server.js        khởi động server, xử lý lỗi
  config/          kết nối CSDL, hàm dùng chung
  middlewares/     xác thực và phân quyền
  routes/          API, mỗi thành viên một file
```

## Danh sách API

Quyền: **Công khai**, **Đăng nhập**, **Quản trị**. API cần đăng nhập phải gửi header `Authorization: Bearer <token>` (token lấy từ API đăng nhập, hạn 1 ngày).

### Nguyễn Đức Quang (`quang.js`)
| Phương thức | Đường dẫn | Quyền | Chức năng |
|---|---|---|---|
| POST | /api/auth/register | Công khai | Đăng ký |
| POST | /api/auth/login | Công khai | Đăng nhập |
| GET, PUT | /api/users/me | Đăng nhập | Xem, sửa hồ sơ |
| GET | /api/users | Quản trị | Danh sách người dùng |
| DELETE | /api/users/:id | Quản trị | Xóa người dùng |

### Vũ Mạnh Dũng (`dung.js`)
| Phương thức | Đường dẫn | Quyền | Chức năng |
|---|---|---|---|
| GET | /api/room-types | Công khai | Loại phòng |
| GET | /api/rooms | Công khai | Tìm phòng (`checkIn`, `checkOut`, `typeId`, `guests`) |
| GET | /api/rooms/:id | Công khai | Chi tiết phòng |
| GET | /api/admin/rooms | Quản trị | Quản lý phòng (`keyword`, `typeId`, `status`) |
| PUT, DELETE | /api/rooms/:id | Quản trị | Sửa, xóa phòng |
| GET, POST | /api/wishlists | Đăng nhập | Xem, thêm phòng yêu thích |
| DELETE | /api/wishlists/:roomId | Đăng nhập | Bỏ yêu thích |

### Nguyễn Văn Duy (`duy.js`)
| Phương thức | Đường dẫn | Quyền | Chức năng |
|---|---|---|---|
| POST | /api/bookings | Đăng nhập | Đặt phòng |
| GET, POST | /api/payments | Đăng nhập | Xem, tạo thanh toán |
| PUT | /api/payments/:id/confirm | Quản trị | Xác nhận đã nhận tiền |
| GET | /api/admin/revenue?year=2026 | Quản trị | Thống kê doanh thu |

### Nguyễn Trần Minh Quân (`quan.js`)
| Phương thức | Đường dẫn | Quyền | Chức năng |
|---|---|---|---|
| GET | /api/bookings/my | Đăng nhập | Lịch sử đặt phòng |
| PUT | /api/bookings/:id/cancel | Đăng nhập | Hủy đơn |
| GET | /api/bookings | Quản trị | Tất cả đơn (`keyword`, `status`) |
| PUT | /api/bookings/:id/status | Quản trị | Đổi trạng thái đơn |
| GET | /api/rooms/:id/reviews | Công khai | Đánh giá của phòng |
| POST | /api/reviews | Đăng nhập | Gửi đánh giá |
| GET | /api/vouchers | Đăng nhập | Danh sách voucher |
| POST | /api/vouchers | Quản trị | Thêm voucher |
| PUT, DELETE | /api/vouchers/:id | Quản trị | Sửa, xóa voucher |

### Vũ Khắc Giáp (`giap.js`)
| Phương thức | Đường dẫn | Quyền | Chức năng |
|---|---|---|---|
| GET | /api/hotels, /api/amenities | Công khai | Danh sách |
| POST | /api/hotels, /api/amenities | Quản trị | Thêm |
| PUT, DELETE | /api/hotels/:id, /api/amenities/:id | Quản trị | Sửa, xóa |
| POST | /api/rooms | Quản trị | Thêm phòng |
| GET | /api/rooms/:id/amenities | Công khai | Tiện nghi của phòng |
| PUT | /api/rooms/:id/amenities | Quản trị | Gán tiện nghi |

## Ví dụ

Đăng nhập:
```json
POST /api/auth/login
{ "email": "lan@example.com", "mat_khau": "123456" }
```

Đặt phòng (`ma_voucher` và `ghi_chu` không bắt buộc):
```json
POST /api/bookings
{ "room_id": 1, "ngay_nhan_phong": "2027-03-01", "ngay_tra_phong": "2027-03-03",
  "so_khach": 2, "ma_voucher": "CHAO2027" }
```

## Giới hạn hiện tại
- Chưa có giao diện người dùng.
- Thanh toán chỉ là mô phỏng, chưa nối cổng thanh toán thật.
