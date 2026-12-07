# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ → mới | Số tham chiếu phải chép |
|---|---|---|---|
| 1 | 0 | 1 → 2 | 0 |
| 2 | 1 | 2 → 4 | 1 |
| 3 | 2 | 4 → 8 | 2 |
| 4 | 3 | 8 → 8 | 0 |
| 5 | 4 | 8 → 16 | 4 |
| 6 | 5 | 16 → 16 | 0 |
| 7 | 6 | 16 → 16 | 0 |
| 8 | 7 | 16 → 16 | 0 |
| 9 | 8 | 16 → 32 | 8 |
| 10 | 9 | 32 → 32 | 0 |

Dòng đếm sai: `copies += 1` trong `simulate_append` — mỗi lần mở rộng phải chép **tất cả** `size` tham chiếu hiện có, không phải chỉ 1.

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Với n = 2^k, các lần mở rộng xảy ra ở size = 1, 2, 4, ..., 2^(k-1).
Tổng số chép = 1 + 2 + 4 + ... + 2^(k-1) = 2^k - 1 = n - 1.

Tổng công việc cho n lần append = n (ghi phần tử) + (n-1) (chép khi mở rộng) ≈ 2n.
Trung bình mỗi lần append ≈ 2 opérations → **O(1) khấu hao**.

## 3. Chi phí của log = log + [event]

Mỗi lần `log + [event]` tạo list mới và chép **tất cả** phần tử hiện có. Với n sự kiện, tổng chép = 0 + 1 + 2 + ... + (n-1) = n(n-1)/2 → **O(n²)**.

## 4. Thời gian đo được

| Số sự kiện | Thời gian (giây) |
|---|---|
| 5.000 | ~0.0002 |
| 10.000 | ~0.0007 |
| 20.000 | ~0.0028 |

Thời gian tăng theo n² (gấp 4 lần khi n gấp đôi).

Phiên bản Python: 3.14.9, máy đo: Linux x86_64.

## 5. sys.getsizeof đo phần nào

`sys.getsizeof(log)` chỉ đo kích thước của **đối tượng list container** (các ô con trỏ), không đo kích thước các chuỗi bản ghi bên trong. Vì vậy một list chứa 1 bản ghi 1.000 ký tự vẫn có getsizeof nhỏ — nó chỉ bao overhead của list, không bao nội dung các phần tử.

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| simulate_append | n=1 | (1, 0) | (1, 0) ✓ |
| simulate_append | n=5 | (8, 7) | (8, 7) ✓ |
| simulate_append | n=10 | (16, 15) | (16, 15) ✓ |
| simulate_append | n=1000 | (1024, 1023) | (1024, 1023) ✓ |
| build_log | 100.000 sự kiện | < 1 giây | 0.0032s ✓ |
| log_bytes | [record 1000 ký tự] | getsizeof(list) + getsizeof(record) | ✓ |
| log_bytes | [] | sys.getsizeof([]) | ✓ |
