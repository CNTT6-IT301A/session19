# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 < TD-11, lo = mid | 6 |
| 2 | 2 | 5 | 3 | Q3-02 | Q3-02 < TD-11, lo = mid | 4 |
| 3 | 3 | 5 | 4 | TD-05 | TD-05 < TD-11, lo = mid | 3 |
| 4 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11, lo = mid | 2 |
| 5 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11, lo = mid | 2 |

Đoạn không ngắn đi ở vòng 4 và giữ nguyên ở vòng 5.

## 2. Câu hỏi soát lỗi trả lời "không"

Câu 3 trả lời “không”: đoạn không ngắn đi sau vòng 4 vì `lo = mid` không bỏ phần tử `mid` đã xét. Cần `lo = mid + 1` ở nhánh lớn hơn và `hi = mid - 1` ở nhánh nhỏ hơn.

## 3. Lỗi thứ hai (tra AA-00)

Nếu chỉ sửa `lo = mid + 1` nhưng chưa sửa `hi = mid`, tra `AA-00` vẫn có thể đứng yên. Khi `routes[mid] > route`, mã nguồn chỉ gán `hi = mid`, giữ lại phần tử vừa xét, nên đoạn không ngắn đi ở trạng thái một phần tử.

## 4. Vì sao Q1-07, BT-02 và Q1-01 không bị treo

Ba truy vấn này dừng trước khi rơi vào trạng thái hai phần tử đứng yên: `Q1-07` tìm thấy ngay; `BT-02` và `Q1-01` nằm ở nhánh trái và dừng khi tìm thấy. Chính vì vậy test chỉ ba truy vấn đầu không phát hiện đủ lỗi.

## 5. Vì sao hàm sau khi sửa luôn dừng

Khi chưa tìm thấy, nhánh đi sang phải gán `lo = mid + 1`, nhánh đi sang trái gán `hi = mid - 1`. Phần tử `mid` vừa xét bị loại khỏi đoạn. Độ dài đoạn giảm ít nhất 1 sau mỗi vòng chưa tìm thấy.

## 6. Số vòng nhiều nhất với 500 tuyến

Với 500 tuyến, số vòng nhiều nhất là `ceil(log2(501)) = 9` vòng.

## 7. Độ phức tạp

Thời gian `O(log n)`, bộ nhớ phụ `O(1)`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng | `None` | `None` |
| Một tuyến, mã nhỏ hơn | `None` | `None` |
| Một tuyến, mã lớn hơn | `None` | `None` |
| Hai tuyến, tìm từng tuyến | `0`, `1` | `0`, `1` |
| Tuyến đầu và tuyến cuối | `0`, `5` | `0`, `5` |
| Mã không có ở giữa | `None` | `None` |
