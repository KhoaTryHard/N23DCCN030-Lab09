# Bài thực hành 09 – Secure RPC & KDC

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

Mô phỏng việc Alice xin khóa phiên từ KDC, xác thực với Bob rồi gọi RPC qua TCP. Kiểm tra cách Bob xử lý yêu cầu hợp lệ, yêu cầu bị sửa và yêu cầu lặp lại.

## 3. Cách thực hiện

Alice, KDC và Bob chạy trong ba tiến trình riêng. KDC cấp khóa phiên và ticket cho Bob. Hai bên xác minh danh tính qua trao đổi thử thách. Kênh RPC dùng AES-CBC và HMAC-SHA256. Bob kiểm tra mã xác thực và tính mới của nonce trước khi thực hiện thao tác.

[Báo cáo giao thức](output/pdf/lab9-design-report.pdf) · [Nhật ký demo](docs/demo-output.txt)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12. Mở PowerShell tại thư mục gốc của bài và cài thư viện cryptography trong môi trường riêng.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m secure_rpc_lab
```

Demo tự khởi động và dừng các tiến trình trên localhost. Mỗi lần chạy tạo khóa riêng. Ảnh chỉ hiển thị nonce rút gọn.

## 5. Kết quả thực hiện

Lệnh ghi hợp lệ đặt Balance = 500. Gói bị sửa bị từ chối với BAD_MAC, revision vẫn là 1. Sau lần ghi hợp lệ tiếp theo, revision tăng lên 2. Khi cùng yêu cầu được gửi lại, Bob trả REPLAY và revision giữ nguyên ở 2.

![Xác thực KDC, ghi Balance và hai lần từ chối](screenshots/rpc.png)

## 6. Kiểm thử

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

45/45 kiểm thử đạt. Đối chiếu cả giá trị và revision để kiểm tra yêu cầu bị từ chối không thay đổi dữ liệu.
