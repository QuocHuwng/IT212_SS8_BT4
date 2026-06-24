# BÀI 4: THỰC HÀNH VIẾT UNIT TEST

# 1. Phác thảo các kịch bản kiểm thử biên cần thiết

## 1.1. Đối với TransactionParser

### Test Case 1: JSON rỗng

Input:

```json
[]
```

Kỳ vọng:

* Không phát sinh Exception.
* Trả về List rỗng.

---

### Test Case 2: JSON sai định dạng

Input:

```json
[
 {
   "id":"TX001"
```

Kỳ vọng:

* Bắt lỗi parse JSON.
* Không làm sập hệ thống.
* Trả về List rỗng.

---

### Test Case 3: amount âm

Input:

```json
[
 {
   "id":"TX001",
   "amount":-100,
   "status":"SUCCESS",
   "transactionDate":"2025-01-01T10:00:00"
 }
]
```

Kỳ vọng:

* Bỏ qua bản ghi.
* Không thêm vào kết quả.

---

### Test Case 4: status không hợp lệ

Input:

```json
[
 {
   "id":"TX001",
   "amount":100,
   "status":"PENDING",
   "transactionDate":"2025-01-01T10:00:00"
 }
]
```

Kỳ vọng:

* Bản ghi bị loại bỏ.

---

### Test Case 5: JSON hợp lệ

Input:

```json
[
 {
   "id":"TX001",
   "amount":1000,
   "status":"SUCCESS",
   "transactionDate":"2025-01-01T10:00:00"
 }
]
```

Kỳ vọng:

* Trả về List chứa đúng 1 phần tử.

---

# 1.2. Đối với LedgerBalanceCalculator

### Test Case 1: Danh sách null

Input:

```java
null
```

Kỳ vọng:

```java
0.0
```

---

### Test Case 2: Danh sách rỗng

Input:

```java
Collections.emptyList()
```

Kỳ vọng:

```java
0.0
```

---

### Test Case 3: Tài khoản số dư âm

Input:

```java
balance = -500
```

Kỳ vọng:

* Không được cộng vào tổng.

---

### Test Case 4: Account null

Input:

```java
List.of(account1, null, account2)
```

Kỳ vọng:

* Bỏ qua phần tử null.

---

### Test Case 5: activeOnly = true

Input:

```java
ACTIVE
INACTIVE
```

Kỳ vọng:

* Chỉ tính ACTIVE.

---

### Test Case 6: activeOnly = false

Kỳ vọng:

* Tính tất cả tài khoản hợp lệ.

---

# 2. Prompt kiểm thử logic do bạn thiết kế

```text
Hãy đóng vai trò Senior QA Engineer chuyên kiểm thử hệ thống ngân hàng.

Nhiệm vụ của bạn là tạo bộ Unit Test hoàn chỉnh cho:

1. TransactionParser
2. LedgerBalanceCalculator

========================
CÔNG NGHỆ
========================

- Java 17
- JUnit 5
- Mockito
- AssertJ (nếu cần)

========================
YÊU CẦU
========================

TransactionParser:

Viết test cho:

1. JSON rỗng
2. JSON lỗi định dạng
3. amount âm
4. status không hợp lệ
5. JSON hợp lệ

LedgerBalanceCalculator:

Viết test cho:

1. accounts = null
2. accounts rỗng
3. account có balance âm
4. account null
5. activeOnly = true
6. activeOnly = false

========================
RÀNG BUỘC
========================

- Sử dụng @ExtendWith(MockitoExtension.class)
- Sử dụng @Mock
- Sử dụng @InjectMocks
- Tên test theo chuẩn Given_When_Then
- Comment giải thích bằng tiếng Việt
- Mỗi test chỉ kiểm tra một hành vi

========================
OUTPUT
========================

Sinh đầy đủ:

- TransactionParserTest
- LedgerBalanceCalculatorTest

Mã nguồn Java hoàn chỉnh.
```

# 3. Minh chứng chạy thực tế (Phản hồi của AI)

## TransactionParserTest.java

```java
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class TransactionParserTest {

    private final TransactionParser parser =
            new TransactionParser();

    @Test
    void givenEmptyJson_whenParse_thenReturnEmptyList() {

        String json = "[]";

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void givenInvalidJson_whenParse_thenReturnEmptyList() {

        String json =
                "[{\"id\":\"TX001\"";

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void givenNegativeAmount_whenParse_thenIgnoreRecord() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":-100,
                    "status":"SUCCESS",
                    "transactionDate":"2025-01-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(0, result.size());
    }

    @Test
    void givenInvalidStatus_whenParse_thenIgnoreRecord() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":100,
                    "status":"PENDING",
                    "transactionDate":"2025-01-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    @Test
    void givenValidJson_whenParse_thenReturnTransactionList() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":1000,
                    "status":"SUCCESS",
                    "transactionDate":"2025-01-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(1, result.size());

        assertEquals(
                "TX001",
                result.get(0).id());
    }
}
```

---

## LedgerBalanceCalculatorTest.java

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.MockitoAnnotations;

import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @BeforeEach
    void setup() {

        MockitoAnnotations.openMocks(this);
    }

    @Test
    void givenNullAccountList_whenCalculate_thenReturnZero() {

        double result =
                calculator.calculateTotalBalance(
                        null,
                        "HN",
                        true);

        assertEquals(0.0, result);
    }

    @Test
    void givenEmptyAccountList_whenCalculate_thenReturnZero() {

        double result =
                calculator.calculateTotalBalance(
                        new ArrayList<>(),
                        "HN",
                        true);

        assertEquals(0.0, result);
    }

    @Test
    void givenNegativeBalance_whenCalculate_thenIgnoreAccount() {

        Account account = new Account();

        account.setBranch("HN");
        account.setStatus("ACTIVE");
        account.setBalance(-1000);

        double result =
                calculator.calculateTotalBalance(
                        List.of(account),
                        "HN",
                        true);

        assertEquals(0.0, result);
    }

    @Test
    void givenNullAccountInsideList_whenCalculate_thenIgnoreNullAccount() {

        Account account = new Account();

        account.setBranch("HN");
        account.setStatus("ACTIVE");
        account.setBalance(500);

        List<Account> accounts =
                new ArrayList<>();

        accounts.add(account);
        accounts.add(null);

        double result =
                calculator.calculateTotalBalance(
                        accounts,
                        "HN",
                        true);

        assertEquals(500, result);
    }

    @Test
    void givenActiveOnlyTrue_whenCalculate_thenCountOnlyActiveAccounts() {

        Account active = new Account();

        active.setBranch("HN");
        active.setStatus("ACTIVE");
        active.setBalance(1000);

        Account inactive = new Account();

        inactive.setBranch("HN");
        inactive.setStatus("INACTIVE");
        inactive.setBalance(2000);

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        true);

        assertEquals(1000, result);
    }

    @Test
    void givenActiveOnlyFalse_whenCalculate_thenCountAllAccounts() {

        Account active = new Account();

        active.setBranch("HN");
        active.setStatus("ACTIVE");
        active.setBalance(1000);

        Account inactive = new Account();

        inactive.setBranch("HN");
        inactive.setStatus("INACTIVE");
        inactive.setBalance(2000);

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        false);

        assertEquals(3000, result);
    }
}
```

# Kết luận

Bộ Unit Test trên bao phủ đầy đủ các trường hợp biên quan trọng của cả TransactionParser và LedgerBalanceCalculator, bao gồm dữ liệu null, dữ liệu rỗng, dữ liệu không hợp lệ, điều kiện lọc nghiệp vụ và các tình huống thường gặp trong môi trường ngân hàng. Việc sử dụng JUnit 5 kết hợp Mockito giúp các bài kiểm thử dễ bảo trì, dễ mở rộng và phù hợp với tiêu chuẩn kiểm thử trong các dự án Java Enterprise.
