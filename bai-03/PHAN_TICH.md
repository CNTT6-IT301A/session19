# Phân tích lỗi: màn hình "Đơn ưu tiên" của khách VIP

## 1. Chạy tay find_phone(vip, "0988888888")

| Vòng | lo | hi | mid | phones[mid] | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 | 3 | 1 | 0912345678 | 0912345678 < 0988888888, lo = 2 |
| 2 | 2 | 3 | 2 | 0938765432 | 0938765432 < 0988888888, lo = 3 |
| 3 | 3 | 3 | 3 | 0977001122 | 0977001122 < 0988888888, lo = 4 |
| 4 | 4 | 3 | không tính | đã thoát vòng | không truy cập phần tử |

Mã hiện tại khởi tạo `hi = len(phones)` nên đoạn biên sai. Trong vòng 3 với `mid = 3` vẫn hợp lệ, sau đó `lo = 4`; rồi vòng lặp vào lại vì `lo <= hi` (`4 <= 4`) và `mid = 4`, gây `IndexError` tại `phones[mid]`. Vòng báo lỗi là vòng lấy `mid = 4`.

## 2. Dòng gây IndexError và câu hỏi soát lỗi

Lỗi xuất phát tại dòng `mid = (lo + hi) // 2` rồi truy cập `phones[mid]`. Theo Lesson 03:
- `lo`, `hi`, `mid` có nằm trong `[0, len - 1]` không? Không ở vòng `mid = 4`.
- Đoạn có ngắn đi? Có ở các vòng 1-3.
- Đoạn còn mấy phần tử? không liên quan trực tiếp.

Số nằm trong list không bị lỗi vì quá trình tìm dừng bằng `return mid` trước khi `lo` vượt hết list. Ví dụ tìm vị trí 0: hàm tìm thấy ngay ở vòng đầu.

## 3. List rỗng

Với `phones = []`, `lo = 0`, `hi = len(phones) = 0`. Vòng lặp `0 <= 0` chạy, `mid = 0`, truy cập `phones[0]` là truy cập phần tử ngoài list rỗng nên `IndexError`.

## 4. Kịch bản sau khi sửa dòng khởi tạo

Sau khi chỉ sửa `hi = len(phones) - 1`:

```plaintext
Đơn ưu tiên: ['GH10021', 'GH10052', 'GH10088']
Tra 0999999999: None
Ngày chưa có khách VIP: []
```

Đơn không bị mất. Khách ở vị trí 0 sẽ bị thiếu nếu điều kiện `if find_phone(...)` vẫn dùng: `find_phone` trả `0`, Python coi `0` là sai nên không thêm mã đơn.

## 5. Lỗi làm mất khách ở vị trí 0

Lệnh cũ `if find_phone(vip_phones, phone):` đã nhầm vị trí `0` là “không tìm thấy”. Do đó khách `0901112233` ở vị trí 0 bị bỏ khỏi danh sách dù `find_phone` trả đúng `0`.

## 6. Điều kiện đúng

Điều kiện đúng là `find_phone(...) is not None`. Không dùng `if find_phone(...) >= 0` vì tìm không thấy trả `None`, và so sánh `None >= 0` sẽ gây `TypeError`.

## 7. Độ phức tạp

Với `m` đơn và `n` số VIP, `priority_orders` có độ phức tạp thời gian `O(m log n)`; bộ nhớ trả về `O(m)`. Tìm tuần tự cho mỗi đơn có `O(mn)`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| VIP rỗng, tìm `0901112233` | `None`; ưu tiên `[]` | Đã chạy qua test |
| Số nhỏ hơn mọi số VIP: `0800000000` | `None` | Đã chạy qua test |
| Số lớn hơn mọi số VIP: `0999999999` | `None` | Đã chạy qua test |
| Số ở vị trí 0: `0901112233` | `0` | Đã chạy qua test |
| Số ở vị trí cuối: `0977001122` | `3` | Đã chạy qua test |
