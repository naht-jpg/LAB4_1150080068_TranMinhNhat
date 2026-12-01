# LAB 4 – TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

**Họ tên:** Trần Minh Nhật
**MSSV:** 1150080068
**Lớp:** 11CNPM1
**Học phần:** An toàn và Bảo mật Thông tin

Chương trình mô phỏng trao đổi khóa **Diffie–Hellman (DH 2048 bit)** giữa Alice và Bob, dùng khóa chung để mã hóa **DES** (bài 4.1), và kết hợp DH với **TCP Socket + AES-GCM** để truyền thông điệp đã mã hóa giữa Client và Server (bài 4.2). Giao diện Java Swing (NetBeans + Maven), lưu lịch sử thao tác trên **SQL Server**.

---

## 1. Cấu trúc thư mục

```
LAB4_1150080068_TranMinhNhat/
├── LAB4_DHSocket/                    # Project Java NetBeans (Maven)
│   ├── pom.xml
│   └── src/main/java/week_04/
│       ├── CryptoUtil.java           # DH, vân tay SHA-256, dẫn xuất khóa DES/AES, DES-CBC, AES-GCM
│       ├── LocalExchange.java        # Đọc / ghi tệp trao đổi trong thư mục data_lab4
│       ├── FileTextIO.java           # Mở / lưu tệp .txt
│       ├── DbConfig.java             # Thông tin kết nối SQL Server (mật khẩu chỉ giữ trong bộ nhớ)
│       ├── HistoryDao.java           # Ghi / đọc bảng dbo.EventHistory
│       ├── SocketProtocol.java       # Bắt tay DH trên TCP, kênh gửi/nhận AES-GCM
│       ├── socket_Server.java        # Bài 4.2 – Server chạy dòng lệnh
│       ├── socket_Client.java        # Bài 4.2 – Client chạy dòng lệnh
│       ├── ServerWorker.java         # Chạy server ở luồng nền cho form Swing
│       └── frm_*.java / frm_*.form   # Các JFrame Form
├── SQL/
│   ├── 01_Tao_CSDL.sql               # Tạo CSDL LAB4_DHSocket và bảng dbo.EventHistory
│   ├── 02_Tao_User_SQL.sql           # Tạo login lab4_user, cấp quyền SELECT/INSERT
│   └── 03_Kiem_Tra.sql               # Xem 20 sự kiện mới nhất và tổng số sự kiện
├── 11CNPM1-Lab13_1150080068-TranMinhNhat.docx   # Báo cáo kèm ảnh minh chứng
└── README.md
```

| Form | Chức năng |
|---|---|
| `frm_Menu` | Cửa sổ chính, mở các bài |
| `frm_KetNoiSQL` | Kết nối SQL Server |
| `frm_LichSu` | Xem lịch sử thao tác |
| `frm_Alice` / `frm_Bob` | Bài 4.1 – Tạo khóa DH, tính bí mật chung, tạo khóa DES |
| `frm_DESCS` | Bài 4.1 – Mã hóa / giải mã DES bằng khóa chung |
| `frm_socket_Server` | Bài 4.2 – TCP Server giao diện Swing |
| `frm_socket_Client` | Bài 4.2 – TCP Client giao diện Swing |

## 2. Yêu cầu phần mềm

- JDK 17 trở lên
- Apache NetBeans (lần build đầu cần Internet để Maven tải thư viện `mssql-jdbc`)
- SQL Server Express + SSMS

Diffie–Hellman, DES, AES và Socket đều dùng thư viện có sẵn của Java (`java.security`, `javax.crypto`, `java.net`), không cần thư viện ngoài.

## 3. Chuẩn bị SQL Server

1. **SQL Server Configuration Manager** → Protocols for SQLEXPRESS → bật **TCP/IP**, mục IPAll đặt **TCP Port = 14333** (để trống TCP Dynamic Ports) → Restart dịch vụ SQL Server (SQLEXPRESS).
2. **SSMS** → Server Properties → Security → chọn **SQL Server and Windows Authentication mode**.
3. Kết nối SSMS bằng Windows Authentication, lần lượt chạy:
   - `SQL/01_Tao_CSDL.sql`
   - `SQL/02_Tao_User_SQL.sql`: script dùng mật khẩu mẫu của bài lab, chỉ dùng trên máy cá nhân. Nếu đổi mật khẩu thì nhập đúng mật khẩu mới trên form kết nối.

Mật khẩu không được ghi trong mã Java: chương trình chỉ nhận mật khẩu khi người dùng gõ trên form `frm_KetNoiSQL`.

## 4. Chạy chương trình

1. NetBeans → **File → Open Project** → chọn thư mục `LAB4_DHSocket`.
2. Nhấp phải project → **Clean and Build** (Shift+F11), chờ `BUILD SUCCESS`.
3. Nhấp phải project → **Run** (F6). Cửa sổ `frm_Menu` hiện ra.
4. Bấm **Kết nối SQL Server** → nhập Server `127.0.0.1`, Port `14333`, Database `LAB4_DHSocket`, User `lab4_user` và mật khẩu → **Test Connection**.

**Bài 4.1 – Alice, Bob, DESCS:**

1. Mở **4.1 Alice** và **4.1 Bob**. Làm đúng thứ tự: Alice **Key Generate** → Bob **Key Generate** → mỗi bên **Key Display** → **Make Secret Key** → **Encrypt Secret Key**.
2. So sánh vân tay SHA-256 và khóa DES ở hai form: phải giống nhau. Các tệp `A.pub`, `B.pub`, `A.txt`, `B.txt` nằm trong `LAB4_DHSocket/data_lab4`.
3. Mở **4.1 DESCS** → **Open Alice's Key** → nhập bản rõ → **Encrypt** → **Open Bob's Key** → **Decrypt**.

**Bài 4.2 – Socket dòng lệnh:** nhấp phải `socket_Server.java` → **Run File**, sau đó nhấp phải `socket_Client.java` → **Run File**. Gõ thông điệp ở tab Output của Client, gõ `exit` để thoát. Dừng server bằng nút Stop đỏ ở tab Output của Server.

**Bài 4.2 – Socket giao diện:** mở **4.2 Socket Server** → **Start** (cổng 12345); mở **4.2 Socket Client** → **Connect** → nhập thông điệp → **Send to Server**.

**Chạy trên hai máy (máy ảo):**

1. Máy Server: chạy `frm_socket_Server` → **Start**, gõ `ipconfig` để lấy IPv4.
2. Khi Windows Firewall hỏi quyền cho Java, chọn **Allow access**.
3. Máy Client: chạy `frm_socket_Client`, nhập IP máy Server, Port `12345` → **Connect** → gửi thông điệp.

Nếu máy kia chưa có NetBeans, có thể chép tệp `target/LAB4_DHSocket-1.0-SNAPSHOT.jar` sang và chạy:

```
java -cp LAB4_DHSocket-1.0-SNAPSHOT.jar week_04.frm_socket_Client
```

**Lịch sử:** bấm **Xem lịch sử** trên menu, hoặc chạy `SQL/03_Kiem_Tra.sql` trong SSMS.

## 5. Dữ liệu kiểm thử

| Bài | Dữ liệu thử | Kết quả |
|---|---|---|
| 4.1 Alice – Bob | Bob bấm Key Display khi Alice chưa tạo khóa | Báo lỗi chưa có tệp `A.pub` |
| 4.1 Alice – Bob | Làm đủ 4 bước | Bí mật chung 256 byte giống nhau; vân tay `927BA113E43E5926`; khóa DES `76287B1EEA653035` ở cả hai bên |
| 4.1 DESCS | `Thông điệp bí mật của Alice gửi Bob` | Mã bằng khóa Alice, giải mã bằng khóa Bob ra đúng bản rõ; Save / Open File hoạt động |
| 4.1 DESCS | Sửa 1 ký tự của khóa rồi giải mã | `Given final block not properly padded` |
| 4.2 Socket dòng lệnh | `Hello Server`, `Xin chao Lab 4` | Server giải mã đúng; vân tay khóa AES hai bên trùng nhau |
| 4.2 Socket giao diện | Thông điệp tiếng Việt có dấu, ngắt rồi kết nối lại | Giải mã đúng; mỗi lần kết nối có vân tay khóa AES khác |
| 4.2 Socket giao diện | Stop server rồi Connect | `Connection refused` |
| Hai máy | Máy thật làm Client, máy ảo VMware làm Server | Kết nối qua mạng LAN, Server giải mã đúng thông điệp |
| SQL Server | Các thao tác ở bài 4.2 | `dbo.EventHistory` có 25 sự kiện, form và SSMS khớp nhau |

Ảnh minh chứng nằm trong báo cáo Word.

> Thư mục `data_lab4` (khóa công khai và khóa DES) chỉ là dữ liệu thử nghiệm sinh ra khi chạy, **không** cần đưa lên repo. Khóa riêng DH chỉ nằm trong bộ nhớ, không được ghi ra tệp.

## 6. Lỗi thường gặp

| Lỗi | Cách sửa |
|---|---|
| `Chưa có tệp ...A.pub` | Alice bấm Key Generate trước, sau đó Bob mới Display |
| Hai vân tay khác nhau | Một bên Generate lại sau khi bên kia đã đọc khóa; làm lại đúng thứ tự Generate → Display → Make Secret |
| `Given final block not properly padded` | Sai khóa DES hoặc bản mã bị sửa; nạp lại đúng khóa từ `A.txt` / `B.txt` |
| `Address already in use: bind` | Cổng 12345 đang được dùng; Stop server cũ hoặc đổi cổng |
| `Connection refused` | Server chưa Start hoặc sai IP / cổng |
| `Connection timed out` (chạy hai máy) | Firewall máy Server chặn hoặc hai máy không cùng mạng; cho phép Java qua Firewall, kiểm tra Network Adapter của máy ảo |
| Chạy file mà không có cửa sổ nào hiện lên | Hàm `main` của form bị trống; thêm `java.awt.EventQueue.invokeLater(() -> new frm_...().setVisible(true));` |
| `Login failed for user 'lab4_user'` | Kiểm tra mật khẩu, bật Mixed Mode rồi Restart dịch vụ |
| `The TCP/IP connection ... port 14333 has failed` | Bật TCP/IP, đặt cổng 14333, Restart dịch vụ |
| `No suitable driver found for jdbc:sqlserver` | Kiểm tra `pom.xml` có `mssql-jdbc`, Clean and Build lại |
| `The INSERT/SELECT permission was denied` | Chạy lại phần GRANT trong `02_Tao_User_SQL.sql` |