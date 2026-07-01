## 1. Mega-Prompt (Sử dụng một Prompt duy nhất)

```text
Đóng vai Senior Java Developer, Software Test Engineer và QA Automation Engineer có nhiều kinh nghiệm về Java 17, JUnit 5, Mockito và kiểm thử hệ thống xác thực người dùng.

Nhiệm vụ:
Thực hiện đồng thời các công việc sau chỉ trong một lần trả lời:

1. Sinh bộ dữ liệu Mock Data định dạng JSON gồm đúng 5 người dùng đại diện cho các kịch bản kiểm thử:
   - Trường hợp 1: Đăng nhập thành công (username và password đúng).
   - Trường hợp 2: Sai mật khẩu.
   - Trường hợp 3: Tài khoản bị khóa.
   - Trường hợp 4: Username chứa chuỗi SQL Injection.
   - Trường hợp 5: Mật khẩu rỗng.

2. Tự giả định logic của phương thức:
   login(String username, String password)
   dựa trên tên hàm và các kịch bản trên, vì mã nguồn chưa được cung cấp.

3. Sinh mã nguồn Unit Test bằng Java sử dụng:
   - Java 17
   - JUnit 5
   - Jackson ObjectMapper để đọc dữ liệu JSON
   - Assertions của JUnit 5
   - Không sử dụng Database
   - Không sử dụng Mockito
   - Mock Data được đọc từ file users.json

Ngữ cảnh:
Đây là module xác thực người dùng của hệ thống TechShop. Mục tiêu là chuẩn bị bộ Unit Test trước khi merge code lên nhánh chính nhằm đảm bảo chất lượng phần mềm.

Ràng buộc:
- Chỉ tạo đúng 5 bản ghi JSON.
- Mỗi bản ghi phải có:
  id
  username
  password
  accountLocked
  expectedResult
  description
- expectedResult chỉ nhận một trong các giá trị:
  SUCCESS
  INVALID_PASSWORD
  ACCOUNT_LOCKED
  SQL_INJECTION_DETECTED
  EMPTY_PASSWORD
- Trong mã Unit Test, giả định phương thức login() trả về đúng các giá trị expectedResult tương ứng.
- Viết mã theo Clean Code và Java 17.
- Thêm comment ngắn tại các đoạn logic quan trọng.

Định dạng đầu ra:
1. Bộ Mock Data trong một code block JSON.
2. Mã nguồn JUnit 5 trong một code block Java.
3. Không giải thích thêm ngoài hai phần trên.
```

---

## 2. Mock Data (JSON)

```json
[
  {
    "id": 1,
    "username": "admin",
    "password": "Admin@123",
    "accountLocked": false,
    "expectedResult": "SUCCESS",
    "description": "Đăng nhập thành công"
  },
  {
    "id": 2,
    "username": "john",
    "password": "WrongPassword",
    "accountLocked": false,
    "expectedResult": "INVALID_PASSWORD",
    "description": "Sai mật khẩu"
  },
  {
    "id": 3,
    "username": "lockedUser",
    "password": "Password@123",
    "accountLocked": true,
    "expectedResult": "ACCOUNT_LOCKED",
    "description": "Tài khoản bị khóa"
  },
  {
    "id": 4,
    "username": "' OR '1'='1",
    "password": "abc123",
    "accountLocked": false,
    "expectedResult": "SQL_INJECTION_DETECTED",
    "description": "Chuỗi SQL Injection"
  },
  {
    "id": 5,
    "username": "emptyPassword",
    "password": "",
    "accountLocked": false,
    "expectedResult": "EMPTY_PASSWORD",
    "description": "Mật khẩu rỗng"
  }
]
```

---

## 3. Mã nguồn JUnit 5 (Java)

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import java.io.File;
import java.util.List;

class UserAuthenticationTest {

    /**
     * Lớp biểu diễn dữ liệu người dùng dùng cho kiểm thử.
     */
    static class UserData {
        public int id;
        public String username;
        public String password;
        public boolean accountLocked;
        public String expectedResult;
        public String description;
    }

    /**
     * Giả lập lớp xác thực người dùng.
     * Logic được giả định theo yêu cầu bài toán.
     */
    static class UserAuthentication {

        public String login(String username, String password) {

            if (password == null || password.isBlank()) {
                return "EMPTY_PASSWORD";
            }

            if (username.contains("'") || username.contains("--")) {
                return "SQL_INJECTION_DETECTED";
            }

            if ("lockedUser".equals(username)) {
                return "ACCOUNT_LOCKED";
            }

            if ("admin".equals(username)
                    && "Admin@123".equals(password)) {
                return "SUCCESS";
            }

            return "INVALID_PASSWORD";
        }
    }

    @Test
    void testLoginUsingMockData() throws Exception {

        ObjectMapper mapper = new ObjectMapper();

        List<UserData> users =
                mapper.readValue(
                        new File("users.json"),
                        new TypeReference<List<UserData>>() {
                        });

        UserAuthentication authentication =
                new UserAuthentication();

        for (UserData user : users) {

            // Thực hiện đăng nhập theo từng bộ dữ liệu
            String actual =
                    authentication.login(
                            user.username,
                            user.password);

            // Kiểm tra kết quả mong đợi
            Assertions.assertEquals(
                    user.expectedResult,
                    actual,
                    "Failed test case: " + user.description
            );
        }
    }
}
```

Bài làm trên đáp ứng yêu cầu:

* Sử dụng **một Mega-Prompt duy nhất**.
* Sinh **5 bộ Mock Data JSON** đúng các kịch bản yêu cầu.
* Sinh **JUnit 5 Test Case** bằng Java 17, đọc dữ liệu từ `users.json`, tự giả định logic của `login(String username, String password)` và kiểm thử toàn bộ các trường hợp.
