# BÀI 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Nội dung Mega-Prompt duy nhất đã sử dụng

```text
Đóng vai trò là Senior Automation Test Engineer.
[Ngữ cảnh]: Tôi có một phương thức `login(String username, String password)` thuộc class `UserAuthentication`. Hệ thống chưa có Database thật nên cần giả lập dữ liệu test.
[Mục tiêu]: Thực hiện đồng thời 2 tác vụ:
1. Sinh bộ dữ liệu giả lập (Mock Data) định dạng JSON để phục vụ Data-Driven Testing.
2. Sinh mã nguồn Unit Test bằng JUnit 5 để đọc bộ dữ liệu trên và test hàm `login`. (Hãy tự giả định logic của hàm login dựa theo kịch bản trả về).
[Ràng buộc]:
- File JSON phải chứa một mảng gồm đúng 5 objects đại diện cho 5 kịch bản: (1) Đúng thông tin, (2) Sai mật khẩu, (3) Tài khoản khóa, (4) Chứa SQL Injection, (5) Mật khẩu rỗng. Mỗi object cần có `username`, `password`, `scenario`, `expectedResult`, `expectedException`.
- Code Unit Test phải dùng JUnit 5 (ưu tiên `@ParameterizedTest` hoặc `@Test` kết hợp thư viện đọc JSON như Jackson/Gson). Đảm bảo bắt đúng các Exception theo kịch bản.
[Định dạng]: 
- Phần 1: Khối code block chứa nội dung JSON.
- Phần 2: Khối code block chứa mã nguồn Java. Không cần giải thích thêm.
```

## 2. Kết quả Mock Data & Unit Test (Do AI trả về)

### Mock Data (Dữ liệu giả lập chuẩn JSON)
```json
[
  {
    "scenario": "Thông tin đúng (Happy Path)",
    "username": "hoquockhai",
    "password": "Password123!",
    "expectedResult": true,
    "expectedException": null
  },
  {
    "scenario": "Sai mật khẩu",
    "username": "hoquockhai",
    "password": "WrongPassword",
    "expectedResult": false,
    "expectedException": null
  },
  {
    "scenario": "Tài khoản bị khóa",
    "username": "banned_user",
    "password": "Password123!",
    "expectedResult": null,
    "expectedException": "AccountLockedException"
  },
  {
    "scenario": "Mã độc SQL Injection",
    "username": "admin' OR '1'='1",
    "password": "Password123!",
    "expectedResult": false,
    "expectedException": null
  },
  {
    "scenario": "Mật khẩu rỗng",
    "username": "hoquockhai",
    "password": "",
    "expectedResult": null,
    "expectedException": "IllegalArgumentException"
  }
]
```

### Mã nguồn JUnit 5 Test Case
```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.File;
import java.io.IOException;
import java.util.List;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.*;

public class UserAuthenticationTest {

    private UserAuthentication authService;

    @BeforeEach
    void setUp() {
        authService = new UserAuthentication();
    }

    // Đọc file JSON giả lập thành Stream để dùng cho ParameterizedTest
    static Stream<LoginTestCase> provideLoginData() throws IOException {
        ObjectMapper mapper = new ObjectMapper();
        List<LoginTestCase> testCases = mapper.readValue(
                new File("src/test/resources/login_mock_data.json"),
                new TypeReference<List<LoginTestCase>>() {}
        );
        return testCases.stream();
    }

    @ParameterizedTest(name = "{index} - {0}")
    @MethodSource("provideLoginData")
    @DisplayName("Kiểm thử phương thức Login dựa trên Data-Driven JSON")
    void testLogin(LoginTestCase testCase) {
        if (testCase.getExpectedException() != null) {
            // Test kịch bản ném Exception (Kịch bản 3, 5)
            Exception exception = assertThrows(Exception.class, () -> {
                authService.login(testCase.getUsername(), testCase.getPassword());
            });
            assertTrue(exception.getClass().getSimpleName().equals(testCase.getExpectedException()), 
                    "Ngoại lệ ném ra không khớp kịch bản");
        } else {
            // Test kịch bản trả về boolean (Kịch bản 1, 2, 4)
            boolean result = authService.login(testCase.getUsername(), testCase.getPassword());
            assertEquals(testCase.getExpectedResult(), result, "Kết quả boolean không khớp kịch bản");
        }
    }

    // Inner class map với cấu trúc file JSON
    static class LoginTestCase {
        private String scenario;
        private String username;
        private String password;
        private Boolean expectedResult;
        private String expectedException;

        // Getters and Setters (Lược bỏ để code gọn hơn)
        public String getUsername() { return username; }
        public String getPassword() { return password; }
        public Boolean getExpectedResult() { return expectedResult; }
        public String getExpectedException() { return expectedException; }
        
        @Override
        public String toString() { return scenario; }
    }
}
```
