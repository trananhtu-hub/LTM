VS Code (hoặc IDE tương đương hỗ trợ extension VS Code như Antigravity IDE).
Extension trong VS Code: Extension Pack for Java (của Microsoft — bên trong đã gồm Language Support for Java(TM) by Red Hat để biên dịch và Debugger for Java để có nút Run Without Debugging).
JDK: Cài sẵn JDK (khuyên dùng JDK 17 hoặc JDK 21 — lưu ý extension Java bản mới bản thân nó cũng cần JDK 17+ hoặc JRE đi kèm để chạy Language Server; còn toàn bộ code bài làm trong dự án đều tương thích từ JDK 8 đến JDK 21).









**Không, đây KHÔNG phải câu lệnh cố định cho mọi máy.**

Lệnh `$env:PATH = "C:\Program Files\Java\jdk1.8.0_181\bin;" + $env:PATH` **chỉ dùng riêng cho máy hiện tại của bạn**, vì:
1. `jdk1.8.0_181` là tên thư mục JDK cài cụ thể trên máy này (sang máy khác có thể là bản khác như `jdk1.8.0_301`, `jdk-17`, `jdk-21` hoặc cài ở thư mục khác).
2. Máy hiện tại bị lỗi `javac` mặc định trong `PATH` nên mới phải chạy dòng đó để ép PowerShell dùng `javac.exe` thật.

---

### Khi sang máy khác (đặc biệt là máy có sẵn Java)
Bạn **không cần gõ** dòng `$env:PATH` đó, mà làm theo đúng cách sau:

1. Mở terminal và gõ thử 2 lệnh kiểm tra:
   ```powershell
   javac -version
   java -version
   ```
2. **Nếu cả 2 lệnh đều in ra số phiên bản (không lỗi):** dùng thẳng `javac` và `java` luôn, **không cần trỏ `PATH` gì cả**:
   ```powershell
   cd "Đường_dẫn_bài"
   javac -encoding UTF-8 TenFile.java
   java TenFile
   ```
cd "D:\LTM\TCP\TCP Byte Stream"
javac -encoding UTF-8 Byte_Cau_5.java
java Byte_Cau_5

3. **Chỉ khi nào** `javac -version` báo lỗi hoặc không nhận lệnh, bạn mới xem máy đó đang có JDK ở đâu (gõ `dir "C:\Program Files\Java"`), rồi trỏ `$env:PATH` đúng vào thư mục `...\bin` có thật trên máy đó.

cd "D:\LTM\TCP\TCP Byte Stream"
javac -encoding UTF-8 Byte_Cau_5.java
java Byte_Cau_5