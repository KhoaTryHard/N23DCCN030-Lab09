# Bài thực hành 09 – Secure RPC & KDC Authentication Proxy Simulator

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 09 – Security in Distributed Systems: Concepts & Design**

Giáo trình: Tanenbaum & van Steen (2nd Edition), Chapter 9 (Section 9.1 & 9.2).

Nguồn đề: slide 39–40 của bài giảng (trang PDF 45–46) và dòng Lecture 09 trong bảng Group 2 - Midterm Exam Labs.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Secure RPC & KDC Authentication Proxy Simulator |
| Language / Stack | Python, Java, or Go (Sockets + Crypto) |
| Architecture & Core Technical Task | 3 socket processes (KDC Daemon, Client, Secure Server) using Needham-Schroeder tickets, AES-CBC, HMAC-SHA256, and Nonces. |
| Key Deliverables | 3-process simulator code, encrypted/authenticated RPC trace log, security report. |
| Grading Rubric | • KDC Handshake & Ticket Generation (35%): Implements Needham-Schroeder ticket granting sequence and session key K_AB.<br>• AES Encryption & HMAC Channel Security (30%): Encrypts RPC payloads with AES-CBC and attaches HMAC-SHA256 integrity tags.<br>• Nonce Replay Mitigation (25%): Enforces nonce verification to detect and reject replayed RPC packets.<br>• Documentation & Code Structure (10%): Clean modular cryptographic code and security design report. |

Nội dung trên slide:

> **Slide 39 – Practical Programming Lab: Secure RPC Proxy Simulator**
>
> **Lab Overview & Assignment Goals**
> - Assignment Title: Secure RPC & KDC Authentication Proxy Simulator.
> - Language: Python, Java, or Go.
> - Architecture: Implement 3 socket processes: KDC Daemon, Client App, and Secure Resource Server.
>
> **Required Implementation Features**
> 1. KDC Authentication: Implement Needham-Schroeder ticket granting sequence.
> 2. Secure RPC Channel: Encrypt RPC payloads using AES-CBC with session key K_AB.
> 3. Integrity Verification: Attach HMAC-SHA256 checksums to all RPC messages.
> 4. Anti-Replay Protection: Enforce nonce verification to detect and reject replayed RPC packets.

> **Slide 40 – Lab Expected Console Trace Log & Evaluation Rubric**
>
> **Sample Console Output Trace**
> ```text
> [CLIENT] Requesting Session Key for Server_Bob from KDC (Nonce R_A = 84920)...
> [KDC] Ticket_Bob Generated | Session Key K_AB Created.
> [CLIENT] Decrypted Response | Ticket_Bob Forwarded to Server_Bob.
> [SERVER] Ticket_Bob Decrypted | Nonce Challenge R_B = 10492 Verified.
> [CLIENT] Secure Channel Established with Server_Bob!
> [CLIENT] Executing Secure RPC: Write('Balance', 500) | Encrypted Payload + HMAC Sent.
> [SERVER] HMAC Verified OK | Decrypted RPC Execution Successful.
> ```
>
> **Grading Rubric**
> - KDC Handshake & Ticket Generation (35%),
> - AES Encryption & HMAC Channel Security (30%),
> - Nonce Replay Mitigation (25%),
> - Documentation & Code Structure (10%).

### Yêu cầu bằng tiếng Việt

Viết chương trình gồm ba tiến trình giao tiếp qua socket: KDC, client và server tài nguyên an toàn.

1. Xác thực theo giao thức Needham-Schroeder, trong đó KDC cấp ticket và khóa phiên K_AB.
2. Mã hóa nội dung RPC bằng AES-CBC với khóa phiên.
3. Gắn HMAC-SHA256 vào mọi thông điệp RPC để kiểm tra tính toàn vẹn.
4. Kiểm tra nonce để phát hiện và từ chối gói RPC bị phát lại.

Sản phẩm cần nộp gồm mã của ba tiến trình, trace RPC đã mã hóa và xác thực, báo cáo bảo mật.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| Ba tiến trình KDC, client, server | [services.py](secure_rpc_lab/services.py), [client.py](secure_rpc_lab/client.py) |
| Needham-Schroeder, ticket và K_AB | [client.py](secure_rpc_lab/client.py), [services.py](secure_rpc_lab/services.py), phần 1 trong [ảnh](screenshots/rpc.png) |
| AES-CBC với khóa phiên | [crypto.py](secure_rpc_lab/crypto.py) |
| HMAC-SHA256 cho mọi thông điệp | [crypto.py](secure_rpc_lab/crypto.py), phần 2 trong [ảnh](screenshots/rpc.png) |
| Nonce chống phát lại | [model.py](secure_rpc_lab/model.py), phần 3 trong [ảnh](screenshots/rpc.png) |
| Trace RPC | [demo-output.txt](docs/demo-output.txt) |
| Báo cáo bảo mật | [BaoCao_Lab09_N23DCCN030.pdf](report/BaoCao_Lab09_N23DCCN030.pdf) |

## 3. Cách thực hiện

```text
Alice ──1. (Alice, Bob, R_A)──────────────► KDC
Alice ◄─2. E_KA(R_A, Bob, K_AB, Ticket)──── KDC
Alice ──3. Ticket, E_KAB(R_A)─────────────► Bob
Alice ◄─4. E_KAB(R_A, R_B)───────────────── Bob
Alice ──5. E_KAB(R_B - 1)─────────────────► Bob
Alice ◄════ RPC: AES-CBC + HMAC-SHA256 ═══► Bob
```

- **Ticket:** KDC tạo khóa phiên K_AB mới cho mỗi yêu cầu. Ticket được mã hóa bằng khóa riêng của Bob và có hạn 120 giây.
- **Kênh RPC:** nội dung mã hóa bằng AES-256-CBC với IV mới cho từng thông điệp. HMAC-SHA256 phủ cả phần mô tả, IV và bản mã. Bên nhận kiểm tra HMAC trước khi giải mã.
- **Chống phát lại:** mỗi thông điệp có nonce 128 bit và số thứ tự. Bob ghi nhớ nonce đã nhận trong phiên và từ chối nonce trùng.

Chữ "Proxy" trong tên bài chỉ lớp bảo mật bọc quanh lời gọi RPC. Chương trình có đúng ba tiến trình như đề yêu cầu.

[Báo cáo bảo mật](report/BaoCao_Lab09_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12. Mở PowerShell tại thư mục gốc của bài và cài thư viện cryptography vào môi trường riêng.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m secure_rpc_lab
```

Demo tự mở KDC và Bob, chạy ba phần rồi đóng các tiến trình. Khóa được tạo mới cho mỗi lần chạy. Màn hình chỉ hiện nonce rút gọn.

## 5. Kết quả thực hiện

| Phần | Thao tác | Kết quả |
|---|---|---|
| 1 | Bắt tay năm bước rồi gọi `Write('Balance', 500)` | Balance = 500, revision = 1 |
| 2 | Sửa 1 bit bản mã của lệnh ghi 999 | `BAD_MAC`, Balance vẫn 500, revision vẫn 1 |
| 3 | Gửi lại nguyên gói ghi đã dùng | `REPLAY`, revision giữ nguyên ở 2 |

Revision tăng sau mỗi lần ghi thành công. So sánh revision cho thấy gói bị từ chối không được thực thi, kể cả khi nó ghi cùng một giá trị.

![Xác thực với KDC, ghi Balance và hai lần từ chối](screenshots/rpc.png)

[Trace đầy đủ](docs/demo-output.txt)

## 6. Kiểm thử

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

45/45 kiểm thử đạt.
