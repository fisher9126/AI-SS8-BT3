# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

**Họ và tên:** Nguyễn Quang Huy  
**Mã sinh viên:** PTIT022  
**Session:** 08 - Thực hành kỹ thuật đặt Prompt nâng cao (Phần 2)

---

## Phần 1: Phân tích các điểm vi phạm Clean Code

### Mã nguồn gốc:

```java
import java.util.List;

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

### Các điểm vi phạm:

| # | Vi phạm | Chi tiết |
|---|---------|----------|
| 1 | **Tên hàm vô nghĩa** | `calc` không mô tả được mục đích — nên đặt là `calculateBranchBalance` hoặc tương tự. |
| 2 | **Tên biến viết tắt** | `a` (Account), `list` (quá chung chung) — không truyền đạt ý nghĩa nghiệp vụ. |
| 3 | **If-else lồng sâu 6 cấp** | Cấu trúc "arrow anti-pattern" — khó đọc, khó bảo trì, dễ gây bug khi thêm logic mới. |
| 4 | **Thiếu null-safety** | `a.getBranch().equals(branch)` sẽ ném `NullPointerException` nếu `getBranch()` trả về null. Nên dùng `Objects.equals()` hoặc đảo thứ tự so sánh. |
| 5 | **Magic string** | `"ACTIVE"` nằm trực tiếp trong code — nên dùng hằng số hoặc enum. |
| 6 | **Trùng lặp logic** | Điều kiện `a.getBalance() > 0` xuất hiện ở cả 2 nhánh if-else — vi phạm nguyên tắc DRY. |
| 7 | **Không có logging** | Không ghi log số lượng tài khoản xử lý, tổng tiền tính được — khó debug khi xảy ra sai lệch số liệu. |
| 8 | **Không có annotation Spring** | Thiếu `@Service`, `@Transactional` — không phù hợp trong môi trường Spring Boot. |

---

## Phần 2: Chuỗi 3 Prompt cải tiến (Refinement Chain)

### Vòng 1 - Robustness & Clean Code

```
Hãy đóng vai trò là một Senior Java Developer chuyên về Clean Code.

Tôi có đoạn mã Java sau thuộc hệ thống ngân hàng SecureBank, dùng để tính tổng số dư 
tài khoản theo chi nhánh:

import java.util.List;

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

Yêu cầu refactor Vòng 1 - Robustness & Clean Code:
1. Loại bỏ cấu trúc if-else lồng sâu bằng kỹ thuật "Guard Clauses" / "Return Early".
2. Đổi tên hàm, tên biến cho rõ nghĩa theo quy ước Clean Code (camelCase, mô tả mục đích).
3. Loại bỏ code trùng lặp (DRY) cho điều kiện kiểm tra balance.
4. Thêm kiểm tra null-safe cho các phép so sánh String.

Chỉ xuất mã Java đã refactor, kèm comment ngắn giải thích từng thay đổi.
```

### Vòng 2 - Maintainability & OOP (Stream API)

```
Tiếp tục cải tiến đoạn code vừa refactor ở Vòng 1.

Yêu cầu refactor Vòng 2 - Maintainability & OOP:
1. Chuyển đổi toàn bộ vòng lặp for-each sang Java 17 Stream API cho ngắn gọn và dễ đọc.
2. Sử dụng Predicate để tách các điều kiện lọc, giúp dễ tái sử dụng và test.
3. Bổ sung annotation @Service và @Transactional(readOnly = true) vì class này hoạt động 
   trong môi trường Spring Boot, chỉ thực hiện truy vấn đọc.
4. Sử dụng hằng số cho magic string "ACTIVE".

Xuất mã Java đã tối ưu hoàn chỉnh.
```

### Vòng 3 - Logging & Context Tuning

```
Tiếp tục cải tiến đoạn code vừa refactor ở Vòng 2.

Yêu cầu refactor Vòng 3 - Logging & Context Tuning:
1. Tích hợp Lombok @Slf4j để sử dụng logger tự động.
2. Thêm log.info ở đầu hàm ghi nhận: tên chi nhánh, tổng số tài khoản đầu vào, 
   chế độ lọc (activeOnly hay tất cả).
3. Thêm log.info ở cuối hàm ghi nhận: số tài khoản hợp lệ được tính và tổng số dư kết quả.
4. Thêm log.warn nếu danh sách đầu vào null hoặc rỗng.
5. Đảm bảo giữ nguyên toàn bộ cải tiến từ Vòng 1 và Vòng 2.

Xuất mã nguồn Java LedgerBalanceCalculator hoàn chỉnh cuối cùng (production-ready).
```

---

## Phần 3: Minh chứng chạy thực tế - Phản hồi Vòng 3 (AI Response Log)

> Dưới đây là toàn bộ phản hồi của AI ở vòng cuối cùng (Vòng 3), chứa mã nguồn hoàn chỉnh:

```
=== PHẢN HỒI CỦA AI - VÒNG 3 ===

Dưới đây là phiên bản cuối cùng (production-ready) của LedgerBalanceCalculator, 
tích hợp đầy đủ cải tiến từ cả 3 vòng:

### LedgerBalanceCalculator.java (Final Version)

```java
package com.securebank.service;

import com.securebank.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Collections;
import java.util.List;
import java.util.Objects;
import java.util.function.Predicate;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String STATUS_ACTIVE = "ACTIVE";

    @Transactional(readOnly = true)
    public double calculateBranchBalance(List<Account> accounts, String branchName, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Account list is null or empty for branch '{}'. Returning 0.", branchName);
            return 0.0;
        }

        log.info("Calculating balance for branch '{}' | Total accounts: {} | Filter: {}",
                branchName, accounts.size(), activeOnly ? "ACTIVE only" : "ALL");

        Predicate<Account> belongsToBranch = account ->
                Objects.equals(account.getBranch(), branchName);

        Predicate<Account> isActiveIfRequired = account ->
                !activeOnly || STATUS_ACTIVE.equals(account.getStatus());

        Predicate<Account> hasPositiveBalance = account ->
                account.getBalance() > 0;

        List<Account> eligibleAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .filter(belongsToBranch)
                .filter(isActiveIfRequired)
                .filter(hasPositiveBalance)
                .toList();

        double totalBalance = eligibleAccounts.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Result for branch '{}' | Eligible accounts: {} | Total balance: {}",
                branchName, eligibleAccounts.size(), totalBalance);

        return totalBalance;
    }
}
```

### Tổng kết các cải tiến qua 3 vòng:

**Vòng 1 - Robustness & Clean Code:**
- Loại bỏ 6 cấp if-else lồng nhau bằng Guard Clause (return sớm khi list null/empty).
- Đổi tên: `calc` → `calculateBranchBalance`, `a` → `account`, `list` → `accounts`, 
  `branch` → `branchName`.
- Loại bỏ code trùng lặp: điều kiện `balance > 0` chỉ xuất hiện 1 lần.
- Null-safe: dùng `Objects.equals()` thay vì `.equals()` trực tiếp.

**Vòng 2 - Maintainability & OOP:**
- Chuyển sang Stream API: code từ ~30 dòng logic giảm còn ~10 dòng, dễ đọc hơn.
- Tách điều kiện lọc thành các Predicate riêng biệt: `belongsToBranch`, 
  `isActiveIfRequired`, `hasPositiveBalance` — dễ test và tái sử dụng.
- Thêm `@Service` và `@Transactional(readOnly = true)` cho Spring Boot context.
- Magic string `"ACTIVE"` → hằng số `STATUS_ACTIVE`.

**Vòng 3 - Logging & Context Tuning:**
- Tích hợp Lombok `@Slf4j` — không cần khai báo Logger thủ công.
- `log.warn` khi danh sách null/rỗng: giúp phát hiện input bất thường.
- `log.info` đầu hàm: ghi nhận branch, số lượng accounts, chế độ lọc.
- `log.info` cuối hàm: ghi nhận số tài khoản hợp lệ và tổng số dư — 
  hữu ích cho đối soát và audit.

=== KẾT THÚC PHẢN HỒI AI ===
```

---

*File: SS08_HW03_NguyenQuangHuy_PTIT022.md*
