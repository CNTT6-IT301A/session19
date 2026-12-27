# Phân tích và thiết kế: cước theo vùng và khối lượng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `table_error` | `limits: list[int]`, `fees: list[int]` | `None` | Chuỗi lý do bảng lỗi |
| `quote` | `zone: str`, `weight: int`, `tables: dict` | Cước là `int` | Chuỗi vùng, khối lượng hoặc bảng lỗi |
| `quote_many` | `orders: list[tuple]`, `tables: dict` | Dòng cước và dòng tổng | Đơn lỗi thành dòng `lỗi: ...`, không cộng tổng |

## 2. Chọn bisect_left hay bisect_right

| Gam (liên tỉnh) | bisect_left | bisect_right | Cước đúng |
|---|---|---|---|
| 500 | 0 | 1 | 32000 |
| 501 | 1 | 1 | 37000 |
| 3000 | 3 | 4 | 52000 |
| 3001 | 4 | 4 | 68000 |

Chữ “đến” gồm cả ngưỡng nên dùng `bisect_left(limits, weight)`: đúng bằng 500 tìm vị trí 0, đúng bằng 3000 tìm vị trí 3.

## 3. Bảng lỗi [500, 500, 2000]

`bisect_left([500, 500, 2000], 500)` trả vị trí chèn đầu tiên là 0. Với 700 nó trả 2. Đây là số nhưng trùng ngưỡng làm thứ tự tìm mức không còn rõ nghĩa. Vì vậy bảng phải được kiểm tra tăng ngặt trước khi tra.

## 4. Thiết kế quote và lưu đồ

1. Chuẩn hóa tên vùng bằng `normalize`.
2. Nếu vùng không có trong `tables`, trả `Vùng không hợp lệ: <tên chuẩn hóa>`.
3. Nếu khối lượng không phải số nguyên dương, trả `Khối lượng không hợp lệ: <weight>`.
4. Lấy `(limits, fees)` của vùng.
5. Gọi `table_error`: kiểm tra số mức trước, sau đó kiểm tra ngưỡng dương và tăng ngặt.
6. Nếu bảng lỗi, trả `Bảng cước lỗi (<vùng>): <lý do>`.
7. Dùng `bisect_left(limits, weight)` lấy mức và trả `fees[level]`.

Lưu đồ: chuẩn hóa -> vùng hợp lệ? -> khối lượng hợp lệ? -> bảng hợp lệ? -> `bisect_left` -> trả cước.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `nội thành, 500` | `22000` | Chạy qua pytest |
| ` ngoại thành , 3000` | `42000` | Chạy qua pytest |
| `LIÊN TỈNH, 3001` | `68000` | Chạy qua pytest |
| `hải đảo, 800` | `Vùng không hợp lệ: hải đảo` | Chạy qua pytest |
| `nội thành, 0` | `Khối lượng không hợp lệ: 0` | Chạy qua pytest |
| Ngưỡng trùng | `Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần` | Chạy qua pytest |
| Thiếu mức cước | `số mức cước phải nhiều hơn số ngưỡng một` | Chạy qua pytest |
| List đơn rỗng | `["Tổng cước: 0"]` | Chạy qua pytest |

## 6. Độ phức tạp và kiểm tra bảng một lần

Với `m` đơn và `k` ngưỡng: tra cước có thời gian `O(m log k)`. Kiểm tra bảng ở từng đơn có thể lặp lại chi phí `O(k)`. Trong `quote_many` có thể kiểm tra mỗi bảng một lần rồi lưu kết quả, nhưng code hiện tại gọi `quote`; nhờ đó `quote` vẫn an toàn khi được gọi độc lập.
