
# PHÂN TÍCH LỖI - NHẬT KÝ GRABBIKE

## 1. Phân tích lỗi simulate_append

Hàm cũ có dòng:

```python
copies += 1
```

Dòng này sai vì khi mảng đầy, chương trình phải chép toàn bộ tham chiếu đang có sang vùng nhớ mới, không phải chỉ chép 1 tham chiếu.

Sửa thành:

```python
copies += size
```

### Bảng các lần mở rộng với 10 lần append

| Lần mở rộng | Size trước khi mở rộng | Capacity cũ | Capacity mới | Số tham chiếu phải chép |
|---|---:|---:|---:|---:|
| 1 | 1 | 1 | 2 | 1 |
| 2 | 2 | 2 | 4 | 2 |
| 3 | 4 | 4 | 8 | 4 |
| 4 | 8 | 8 | 16 | 8 |

Tổng số tham chiếu đã chép:

1 + 2 + 4 + 8 = 15.

### Công thức tổng số tham chiếu đã chép

Với n = 2^k lần append:

Số tham chiếu được chép:

1 + 2 + 4 + ... + 2^(k-1)

Đây là cấp số nhân có tổng:

2^k - 1 = n - 1.

Vì vậy, tổng số lần chép là O(n).

Tuy nhiên, tính trung bình cho mỗi lần append:

(n - 1) / n < 1.

Do đó, append có độ phức tạp O(1) khấu hao.

## 2. Phân tích lỗi build_log

Code cũ:

```python
log = log + [event]
```

Mỗi lần thực hiện, Python tạo một list mới và chép toàn bộ phần tử cũ sang list mới, sau đó thêm event.

Với mỗi lần thêm phần tử, số tham chiếu phải chép lần lượt là:

0 + 1 + 2 + 3 + ... + (n - 1).

Với 100.000 sự kiện:

100.000 × 99.999 / 2 = 4.999.950.000 tham chiếu.

Tổng độ phức tạp là O(n²).

Cách sửa:

```python
log.append(event)
```

append thêm phần tử trực tiếp vào list. Độ phức tạp khấu hao của mỗi lần append là O(1).

Tổng độ phức tạp xây dựng nhật ký là O(n).

## 3. Đo thời gian build_log phiên bản cũ

Để đo thời gian, sử dụng module time:

```python
import time

def old_build_log(events):
    log = []
    for event in events:
        log = log + [event]
    return log

for n in (5000, 10000, 20000):
    events = [f"GB{k}" for k in range(n)]

    start = time.perf_counter()
    old_build_log(events)
    end = time.perf_counter()

    print(n, "sự kiện:", round(end - start, 4), "giây")
```

Nhận xét:

- Khi số lượng sự kiện tăng gấp đôi, thời gian xử lý tăng khoảng 4 lần.
- Khi số lượng sự kiện tăng lên nhiều lần, thời gian tăng rất nhanh.
- Nguyên nhân là thao tác nối list tạo list mới và chép lại các phần tử cũ.
- Đây là độ phức tạp O(n²).

Thời gian thực tế phụ thuộc vào máy tính và môi trường chạy Python.

## 4. Phân tích lỗi log_bytes

Code cũ:

```python
return sys.getsizeof(log)
```

Hàm sys.getsizeof(log) chỉ đo dung lượng của đối tượng list, bao gồm phần cấu trúc và vùng chứa các tham chiếu.

Nó không tính dung lượng của những đối tượng mà list đang tham chiếu tới.

Vì vậy, list chứa một bản ghi dài 1.000 ký tự vẫn có thể có getsizeof nhỏ hơn 400 byte.

Cách sửa:

```python
total = sys.getsizeof(log)

for record in log:
    total += sys.getsizeof(record)

return total
```

Như vậy, dung lượng nhật ký bao gồm:

- Dung lượng của list.
- Dung lượng của từng bản ghi trong list.

Độ phức tạp của log_bytes là O(n).

## 5. Ba bộ dữ liệu kiểm thử

### Bộ 1: Nhật ký rỗng và một lần append

- simulate_append(1) → (1, 0).
- log_bytes([]) → dung lượng của list rỗng.

### Bộ 2: Nhật ký 5 chuyến

- simulate_append(5) → (8, 7).
- build_log(["GB2000", "GB2001", "GB2002", "GB2003", "GB2004"]) phải giữ nguyên thứ tự.
- log_bytes(log) phải lớn hơn dung lượng riêng của list vì còn tính các bản ghi.

### Bộ 3: Dữ liệu lớn

- simulate_append(1000) → (1024, 1023).
- log_bytes(["A" * 1000]) > 400 phải trả về True.
- build_log với 100.000 sự kiện phải tạo đủ 100.000 dòng.

## 6. Kết luận

Đã xác định và sửa ba lỗi:

- simulate_append: sửa cách tính số tham chiếu được chép khi mở rộng mảng.
- build_log: thay phép nối list bằng append để tránh độ phức tạp O(n²).
- log_bytes: tính cả dung lượng list và các bản ghi bên trong.

Sau khi sửa, chương trình đáp ứng yêu cầu về kết quả mô phỏng, dung lượng nhật ký và hiệu năng xử lý 100.000 chuyến.
