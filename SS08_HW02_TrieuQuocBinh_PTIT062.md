# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi (Debugging Prompt) thiết kế cho AI

Dưới đây là prompt tối ưu được thiết kế theo quy trình debug 3 bước chuẩn hóa (Cung cấp ngữ cảnh -> Yêu cầu phân tích nguyên nhân gốc rễ -> Ràng buộc giải pháp an toàn):

```markdown
Hãy đóng vai trò là một chuyên gia Debugger Java chuyên nghiệp.
Tôi đang gặp sự cố sập hệ thống khi chạy phương thức lưu giao dịch vào cơ sở dữ liệu. Dưới đây là thông tin chi tiết:

[Mã nguồn nghi ngờ gây lỗi (Java)]
```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {
    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
```

[Dấu vết lỗi ở Console (Stack Trace)]
```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
 INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
```

[Yêu cầu gỡ lỗi]
1. Hãy giải nghĩa thông báo lỗi trên và chỉ ra nguyên nhân gốc rễ (Root Cause) xảy ra lỗi tại dòng 13 của `TransactionRepository.java`.
2. Thực hiện tối ưu hóa lại phương thức `saveTransaction`:
   - Bổ sung logic kiểm tra xem `userId` có tồn tại trong bảng `USERS` (cơ sở dữ liệu) trước khi thực hiện câu lệnh INSERT.
   - Nếu `userId` không tồn tại, hãy ném ra một ngoại lệ tùy chỉnh tên là `UserNotFoundException` (hãy tự định nghĩa thêm class ngoại lệ này) thay vì để cơ sở dữ liệu ném lỗi khóa ngoại làm sập hệ thống.
3. Xuất ra mã nguồn Java sửa đổi hoàn chỉnh, sạch và an toàn cho cả class `TransactionRepository` và `UserNotFoundException`.
```

---

## 2. Minh chứng chạy thực tế với AI

Dưới đây là toàn bộ phản hồi bằng văn bản của AI sau khi xử lý prompt gỡ lỗi trên:

```markdown
Chào bạn, tôi là chuyên gia Debugger Java. Dưới đây là phân tích chi tiết về lỗi và giải pháp khắc phục triệt để bằng mã nguồn an toàn.

### 1. Phân tích nguyên nhân gốc rễ (Root Cause Analysis)

Dựa trên Stack Trace được cung cấp:
- **Ngoại lệ ném ra:** `JdbcSQLIntegrityConstraintViolationException` từ database H2.
- **Chi tiết thông điệp:** `Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"`.
- **Vị trí gây lỗi:** Dòng 13 trong file `TransactionRepository.java` (gọi câu lệnh `ps.executeUpdate()`).

**Nguyên nhân gốc rễ:**
Trong cơ sở dữ liệu quan hệ của bạn, bảng `transactions` có thiết lập một ràng buộc khóa ngoại (Foreign Key Constraint) tên là `CONSTRAINT_FOREIGN_KEY_USER` liên kết cột `user_id` với cột `id` của bảng `users`. 
Khi bạn gọi hàm `saveTransaction` với tham số `userId` là `99` (thể hiện qua ký hiệu `(99)` ở thông báo lỗi), cơ sở dữ liệu đã tìm kiếm khóa chính tương ứng có giá trị `99` trong bảng `users` nhưng **không tìm thấy**. Vì thế, database đã từ chối thực hiện hành động insert này và ném lỗi vi phạm toàn vẹn tham chiếu. Việc để database trực tiếp ném ra ngoại lệ này ở tầng thấp mà không kiểm tra trước dẫn đến lỗi sập ứng dụng ở tầng JVM.

---

### 2. Giải pháp tối ưu hóa và Mã nguồn Java sửa đổi

Để giải quyết vấn đề này, chúng ta cần:
1. Tạo một Custom Exception tên là `UserNotFoundException` (kế thừa từ `Exception` hoặc `RuntimeException` - ở đây tôi chọn `RuntimeException` để mã nguồn sạch hơn, hoặc `Exception` nếu bạn muốn ràng buộc xử lý ngoại lệ ở tầng gọi).
2. Thực hiện truy vấn kiểm tra sự tồn tại của `userId` trong bảng `users` bằng câu lệnh `SELECT 1 FROM users WHERE id = ?`.
3. Chỉ khi người dùng tồn tại, ta mới thực hiện câu lệnh `INSERT`.

#### Định nghĩa Custom Exception: `UserNotFoundException.java`
```java
package com.securebank.exception;

/**
 * Ngoại lệ tùy chỉnh ném ra khi không tìm thấy người dùng trong cơ sở dữ liệu.
 */
public class UserNotFoundException extends Exception {
    
    public UserNotFoundException(String message) {
        super(message);
    }
}
```

#### Lớp Repository đã tối ưu: `TransactionRepository.java`
```java
package com.securebank.repository;

import com.securebank.exception.UserNotFoundException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {
    
    private Connection connection;

    /**
     * Lưu giao dịch mới vào cơ sở dữ liệu.
     * Trước khi lưu, phương thức sẽ kiểm tra xem userId có tồn tại trong hệ thống hay không.
     *
     * @param transactionId Mã giao dịch
     * @param userId        Mã người dùng
     * @param amount        Số tiền giao dịch
     * @throws UserNotFoundException Nếu không tìm thấy userId trong bảng Users
     * @throws Exception             Nếu xảy ra lỗi SQL hoặc kết nối khác
     */
    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // 1. Kiểm tra userId có tồn tại trong bảng USERS hay không
        if (!checkUserExists(userId)) {
            throw new UserNotFoundException("Không thể thực hiện giao dịch vì người dùng với ID " + userId + " không tồn tại.");
        }

        // 2. Thực hiện chèn dữ liệu giao dịch sau khi đã xác thực khóa ngoại an toàn
        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        try (PreparedStatement ps = connection.prepareStatement(insertSql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        }
    }

    /**
     * Hàm helper kiểm tra sự tồn tại của user.
     */
    private boolean checkUserExists(Long userId) throws Exception {
        if (userId == null) {
            return false;
        }
        
        String checkSql = "SELECT 1 FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(checkSql)) {
            ps.setLong(1, userId);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next(); // Trả về true nếu tìm thấy bản ghi người dùng
            }
        }
    }
}
```

### Ưu điểm của giải pháp này:
- **Ngăn ngừa lỗi sập ứng dụng (Fail-Safe):** Ngoại lệ `UserNotFoundException` được ném ra chủ động ở tầng nghiệp vụ/repository giúp hệ thống xử lý lỗi thân thiện hơn (ví dụ: trả về HTTP status 404 cho API thay vì HTTP 500 lỗi hệ thống).
- **Giải phóng tài nguyên tự động:** Sử dụng cú pháp `try-with-resources` của Java cho cả hai khối lệnh `PreparedStatement` giúp giải phóng kết nối và tài nguyên SQL tự động, tránh hiện tượng rò rỉ kết nối (connection leak).
```