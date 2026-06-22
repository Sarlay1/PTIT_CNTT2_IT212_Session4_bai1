# BÀI 1: PHÂN TÍCH & LỰA CHỌN (THỰC HÀNH THIẾT KẾ PROMPT TỐI ƯU HÓA MÃ NGUỒN)

## Đáp án lựa chọn

**Phương án B**

---

## Phân tích tại sao phương án B là tối ưu nhất

Phương án B là lựa chọn tốt nhất vì đáp ứng đầy đủ 5 thành phần cốt lõi của Prompt Engineering:

1. Vai trò (Role)
2. Mục tiêu (Goal)
3. Ngữ cảnh (Context)
4. Ràng buộc (Constraint)
5. Định dạng (Format)

Nhờ đó AI có thể hiểu chính xác yêu cầu và thực hiện refactor đúng hướng mà vẫn bảo toàn nghiệp vụ.

---

## 1. Role (Vai trò)

Prompt B xác định rõ:

> "Hãy đóng vai trò là một Java Senior Developer."

### Ý nghĩa

* Định hướng AI suy nghĩ như một lập trình viên Java giàu kinh nghiệm.
* Ưu tiên Clean Code, khả năng bảo trì và tính dễ đọc.
* Hạn chế việc tạo ra các giải pháp quá phức tạp hoặc không phù hợp.

### Lợi ích

AI sẽ ưu tiên:

* Guard Clauses
* Clean Code
* Refactoring an toàn
* Dễ bảo trì

---

## 2. Goal (Mục tiêu)

Prompt B xác định rất rõ:

> "Tái cấu trúc logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

### Ý nghĩa

Mục tiêu cụ thể:

* Không phải tối ưu hiệu năng.
* Không phải viết lại toàn bộ chương trình.
* Không phải chuyển sang thiết kế khác.

Mà là:

* Giảm nested if-else.
* Sử dụng guard clauses.

### Lợi ích

AI biết chính xác kỹ thuật refactor cần áp dụng.

---

## 3. Context (Ngữ cảnh)

Prompt B cung cấp:

> "class DiscountService"

và mô tả đây là bài toán refactor logic rẽ nhánh lồng nhau.

### Ý nghĩa

AI hiểu rằng:

* Đây là mã nguồn Java đang hoạt động.
* Mục tiêu là cải thiện khả năng đọc hiểu.
* Không phải phát triển tính năng mới.

---

## 4. Constraint (Ràng buộc)

Prompt B quy định:

> Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu.

> Không thay đổi kiểu dữ liệu đầu vào/đầu ra.

> Sử dụng Java 11.

### Ý nghĩa

Đây là thành phần quan trọng nhất.

AI bị giới hạn:

* Không được thay đổi business logic.
* Không được thay đổi method signature.
* Không được viết lại theo hướng khác làm sai nghiệp vụ.

### Lợi ích

Giảm nguy cơ:

* Sai kết quả tính toán.
* Mất tương thích với hệ thống cũ.
* Phát sinh lỗi trong quá trình refactor.

---

## 5. Format (Định dạng)

Prompt B yêu cầu:

> Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.

### Ý nghĩa

Đảm bảo đầu ra:

* Có code hoàn chỉnh.
* Có giải thích.
* Dễ học tập và đánh giá.

---

## Đánh giá phương án B theo mô hình 5 thành phần

| Thành phần | Đáp ứng |
| ---------- | ------- |
| Role       | Có      |
| Goal       | Có      |
| Context    | Có      |
| Constraint | Có      |
| Format     | Có      |

=> Đáp ứng đầy đủ mô hình Prompt Engineering.

---

## Tại sao loại phương án A?

### Nội dung

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

#### Thiếu Role

Không xác định AI là ai.

#### Thiếu Goal rõ ràng

"Đẹp hơn" là khái niệm rất mơ hồ.

AI có thể:

* Đổi tên biến.
* Thêm comment.
* Chuyển sang switch-case.
* Tách hàm.

Không chắc sẽ dùng Guard Clauses.

#### Thiếu Context

Không nêu rõ mục tiêu Clean Code hay giảm nested conditions.

#### Thiếu Constraint

Không yêu cầu:

* Giữ nguyên nghiệp vụ.
* Không đổi kiểu dữ liệu.

AI có thể vô tình làm thay đổi logic.

#### Thiếu Format

Không quy định cách trình bày kết quả.

### Kết luận

Prompt quá chung chung nên chất lượng phản hồi không ổn định.

---

## Tại sao loại phương án C?

### Nội dung

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

#### Không đúng mục tiêu đề bài

Đề bài yêu cầu:

> Sử dụng Guard Clauses.

Nhưng Prompt C lại yêu cầu:

> Java Stream API.

Đây là hai hướng hoàn toàn khác nhau.

---

#### Stream API không phù hợp

Đoạn code hiện tại:

```java
if (...) {
    ...
}
```

là logic điều kiện.

Trong khi Stream API được thiết kế cho:

* Collection Processing
* Filtering
* Mapping
* Aggregation

Không phù hợp để xử lý cây điều kiện nghiệp vụ.

---

#### Nguy cơ làm code khó đọc hơn

AI có thể cố viết:

```java
Optional.of(...)
      .filter(...)
      .map(...)
```

hoặc các biểu thức lambda phức tạp.

Mặc dù ngắn hơn nhưng:

* Khó hiểu hơn.
* Không còn tinh thần Guard Clauses.

---

#### Thiếu Constraint

Không yêu cầu:

* Giữ nguyên nghiệp vụ.
* Giữ nguyên kiểu dữ liệu.

Dễ dẫn đến thay đổi hành vi chương trình.

---

## So sánh các phương án

| Tiêu chí              | A | B | C  |
| --------------------- | - | - | -- |
| Có Role               | ❌ | ✅ | ❌  |
| Có Goal rõ ràng       | ❌ | ✅ | ⚠️ |
| Có Context            | ❌ | ✅ | ⚠️ |
| Có Constraint         | ❌ | ✅ | ❌  |
| Có Format             | ❌ | ✅ | ❌  |
| Yêu cầu Guard Clauses | ❌ | ✅ | ❌  |
| Bảo toàn nghiệp vụ    | ❌ | ✅ | ⚠️ |

---

## Kết luận

**Phương án B là đáp án chính xác.**

Vì đây là phương án duy nhất cung cấp đầy đủ:

* Vai trò (Role)
* Mục tiêu (Goal)
* Ngữ cảnh (Context)
* Ràng buộc (Constraint)
* Định dạng (Format)

Đồng thời chỉ rõ kỹ thuật cần áp dụng là **Guard Clauses (return sớm)**, yêu cầu **giữ nguyên nghiệp vụ** và **không thay đổi đầu vào/đầu ra**, giúp AI refactor mã nguồn an toàn và đúng mục tiêu Clean Code.
