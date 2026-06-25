# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## Phân tích các điểm vi phạm Clean Code của đoạn mã thô

| STT | Vi phạm | Vị trí | Mô tả |
|-----|---------|--------|-------|
| 1 | **Tên biến vô nghĩa** | `list`, `a`, `branch` | Không thể hiện được ngữ cảnh. `list` là danh sách gì? `a` là tài khoản hay giao dịch? |
| 2 | **If-else lồng nhau sâu 5 cấp** | Dòng 7-18 | Độ phức tạp Cyclomatic cao (>10), khó đọc, khó maintain, khó test |
| 3 | **Không xử lý ngoại lệ** | `a.getBalance()` | Có thể gây NullPointerException nếu balance null (dùng Double) |
| 4 | **Không có logging** | Toàn bộ | Khi lỗi xảy ra, không có thông tin để debug |
| 5 | **Thiếu kiểm tra branch** | `a.getBranch().equals(branch)` | NullPointerException nếu a.getBranch() null |
| 6 | **Trả về số âm không được kiểm soát** | `double total = 0` | Nếu tất cả balance đều `> 0`, tổng luôn >= 0, nhưng dùng `Double` primitive có thể overflow |
| 7 | **Không dùng Stream/OOP** | Toàn bộ | Code hoàn toàn thủ tục, không tận dụng Java 8+ Stream API |
| 8 | **Thiếu documentation** | Toàn bộ | Không có JavaDoc, không có comment nghiệp vụ |

---

## Chi tiết nội dung 3 lượt Prompt tương ứng 3 vòng cải tiến

### Vòng 1 (Robustness & Clean Code)

````markdown
# Vòng 1: Robustness & Clean Code

Bạn là Senior Java Developer. Hãy refactor class LedgerBalanceCalculator sau:

```java
public class LedgerBalanceCalculator {
    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;
        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }
        return total;
    }
}
```

## Yêu cầu vòng 1
1. Loại bỏ if-else lồng nhau sâu bằng kỹ thuật **Guard Clauses** (Return Early)
2. Đổi tên biến rõ nghĩa theo Clean Code:
   - `list` → `accounts`
   - `a` → `account`
   - `branch` → `branchCode`
   - `calc` → `calculateTotalBalance`
3. Kiểm tra null cho `account.getBranch()` và `account.getStatus()` và `account.getBalance()`
4. Sử dụng `double` primitive an toàn (không null)
5. Giữ nguyên logic: chỉ cộng balance > 0, lọc activeOnly nếu true
````

### Vòng 2 (Maintainability & OOP)

````markdown
# Vòng 2: Maintainability & OOP

Tiếp tục tối ưu class LedgerBalanceCalculator sau vòng 1.

```java
// Code from vòng 1 - đã dùng Guard Clauses, rename biến
public class LedgerBalanceCalculator {
    public double calculateTotalBalance(List<Account> accounts, String branchCode, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            return 0.0;
        }
        double total = 0.0;
        for (Account account : accounts) {
            if (account == null) continue;
            if (account.getBranch() == null) continue;
            if (!account.getBranch().equals(branchCode)) continue;
            if (activeOnly && !"ACTIVE".equals(account.getStatus())) continue;
            if (account.getBalance() == null || account.getBalance() <= 0) continue;
            total += account.getBalance();
        }
        return total;
    }
}
```

## Yêu cầu vòng 2
1. Chuyển đổi thuật toán từ vòng lặp for sang **Java 17 Stream API**
2. Sử dụng **method references** và lambda
3. Bổ sung **@Transactional(readOnly = true)** ở cấp class (giả định Spring Boot)
4. Tách logic lọc thành private method riêng để dễ test
5. Giữ nguyên Guard Clauses nhưng trong phong cách Stream
6. Kết quả vẫn là `double` tổng số dư
````

### Vòng 3 (Logging & Context Tuning)

````markdown
# Vòng 3: Logging & Context Tuning

Tiếp tục nâng cấp class LedgerBalanceCalculator sau vòng 2.

```java
// Code from vòng 2 - đã dùng Stream API + @Transactional
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {
    
    public double calculateTotalBalance(List<Account> accounts, String branchCode, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            return 0.0;
        }
        
        List<Account> filtered = accounts.stream()
            .filter(Objects::nonNull)
            .filter(a -> a.getBranch() != null)
            .filter(a -> branchCode.equals(a.getBranch()))
            .filter(a -> !activeOnly || "ACTIVE".equals(a.getStatus()))
            .filter(a -> a.getBalance() != null && a.getBalance() > 0)
            .toList();
        
        return filtered.stream()
            .mapToDouble(Account::getBalance)
            .sum();
    }
}
```

## Yêu cầu vòng 3
1. Tích hợp **Lombok @Slf4j** để có logger tự động
2. Log ở cấp độ **info**:
   - Số lượng tài khoản đầu vào (`accounts.size()`)
   - Số lượng tài khoản sau khi lọc (`filtered.size()`)
   - Tổng số dư tính được
3. Log ở cấp độ **debug**:
   - Danh sách ID của các tài khoản bị lọc bỏ
4. Giữ tất cả chức năng từ vòng 1 và vòng 2
5. Code production-ready, clean, có JavaDoc ngắn
````

---

## Minh chứng chạy thực tế - Log phản hồi lượt chat cuối (Vòng 3)

````markdown
## Kết quả sau 3 vòng Refactor - LedgerBalanceCalculator hoàn chỉnh

```java
package com.securebank.calculator;

import com.securebank.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;
import java.util.stream.Collectors;

/**
 * Calculates the total ledger balance for accounts belonging
 * to a specific branch, with optional active-only filtering.
 * <p>
 * Production-ready implementation using Stream API, Guard Clauses,
 * and comprehensive logging via Lombok @Slf4j.
 */
@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    /**
     * Calculates the sum of all positive balances for accounts
     * matching the given branch code.
     *
     * @param accounts   list of accounts to evaluate
     * @param branchCode branch identifier to filter by
     * @param activeOnly if true, only ACTIVE-status accounts are included
     * @return total balance sum, or 0.0 if input is null/empty
     */
    public double calculateTotalBalance(List<Account> accounts, String branchCode, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Account list is null or empty for branch '{}'", branchCode);
            return 0.0;
        }

        log.info("Starting balance calculation for branch '{}' with {} accounts (activeOnly={})",
                branchCode, accounts.size(), activeOnly);

        List<Account> filtered = filterAccounts(accounts, branchCode, activeOnly);

        double total = filtered.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Branch '{}': filtered {} / {} accounts, total balance = {}",
                branchCode, filtered.size(), accounts.size(), total);

        return total;
    }

    /**
     * Applies all filtering rules: non-null, matching branch,
     * optional active status, positive balance.
     */
    private List<Account> filterAccounts(List<Account> accounts, String branchCode, boolean activeOnly) {
        List<Account> filtered = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> account.getBranch() != null)
                .filter(account -> branchCode.equals(account.getBranch()))
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .filter(account -> account.getBalance() != null && account.getBalance() > 0)
                .toList();

        if (log.isDebugEnabled()) {
            List<Long> skippedIds = accounts.stream()
                    .filter(Objects::nonNull)
                    .filter(account -> !filtered.contains(account))
                    .map(Account::getId)
                    .collect(Collectors.toList());
            log.debug("Skipped account IDs: {}", skippedIds);
        }

        return filtered;
    }
}
```

## Giả định class Account

```java
package com.securebank.model;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class Account {
    private Long id;
    private String branch;
    private String status;
    private Double balance;
}
```

## So sánh trước và sau Refactor

| Tiêu chí | Trước (Original) | Sau (Vòng 3) |
|----------|-----------------|---------------|
| **Số dòng code** | 22 dòng | ~65 dòng (có log + JavaDoc) |
| **Cyclomatic Complexity** | 12 (rất cao) | 3 (thấp) |
| **Null-safety** | Không (NPE khi getBranch/Status null) | Có (Guard Clauses + Objects::nonNull) |
| **Logging** | Không | info + debug đầy đủ context |
| **Đặt tên** | `list`, `a`, `calc` | `accounts`, `account`, `calculateTotalBalance` |
| **Xử lý rỗng** | Trả về 0 nếu list null | Trả về 0 + log.warn |
| **Spring Integration** | Không | @Service + @Transactional(readOnly = true) |
| **Testing** | Khó (logic lồng nhau) | Dễ (Stream đơn giản, có thể test riêng filterAccounts) |

## Ví dụ log output

```
INFO  - Starting balance calculation for branch 'HN-001' with 150 accounts (activeOnly=true)
INFO  - Branch 'HN-001': filtered 89 / 150 accounts, total balance = 4523000.75
```

Trường hợp lỗi:
```
WARN  - Account list is null or empty for branch 'HN-001'
```
````
