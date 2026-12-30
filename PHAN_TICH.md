# Phân tích lỗi: hàm đo hiệu năng

## 1. Tính tay thời gian thật ở n = 1.000

Với n = 1.000:

- Thời gian tạo dữ liệu: `0.05 giây = 50 ms`.
- Thời gian quét danh mục: `0.002 giây = 2 ms` nếu không có NOISE.

Vậy thời gian thực tế của hàm `scan_catalog` là 2 ms, không tính thời gian tạo dữ liệu.

Mã hiện tại bấm giờ cả `make_input(n)` và `func(data)` nên kết quả bị sai.

## 2. Lỗi bấm giờ cả phần tạo dữ liệu

Dòng gây lỗi:

```python
data = make_input(n)
```

Dòng này đang nằm bên trong vòng lặp đo thời gian, giữa hai lần đọc đồng hồ.

Theo đặc tả, dữ liệu phải được tạo một lần bên ngoài phần bấm giờ.

Mã hiện tại gọi `make_input(n)` 5 lần cho mỗi kích thước. Sau khi sửa chỉ gọi 1 lần, giảm 4 lần gọi cho mỗi kích thước.

## 3. Lỗi giữ sai lần chạy

Mã hiện tại:

```python
best = 0

if elapsed > best:
    best = elapsed
```

Điều kiện `elapsed > best` khiến chương trình giữ thời gian lớn nhất.

Cần sửa thành:

```python
best = float("inf")

if elapsed < best:
    best = elapsed
```

Như vậy, chương trình sẽ giữ lần chạy có thời gian nhỏ nhất, hạn chế ảnh hưởng của việc máy tính bận.

## 4. Lỗi đơn vị

Đồng hồ `clock()` trả thời gian theo giây, nhưng bảng yêu cầu mili giây.

Mã hiện tại thiếu phép nhân 1000.

Cần sửa:

```python
rows.append((n, best * 1000))
```

## 5. Bảng số đo sau khi sửa

Dãy NOISE:

```python
NOISE = [0.004, 0.0, 0.001, 0.0005, 0.002]
```

| n | Thời gian từng lần chạy (ms) | Lần được giữ | Tỉ lệ |
|---|---|---|---|
| 1.000 | 6; 2; 3; 2.5; 4 | Lần 2: 2 ms | - |
| 2.000 | 8; 4; 5; 4.5; 6 | Lần 2: 4 ms | x2.0 |
| 4.000 | 12; 8; 9; 8.5; 10 | Lần 2: 8 ms | x2.0 |
| 8.000 | 20; 16; 17; 16.5; 18 | Lần 2: 16 ms | x2.0 |

Kết quả bảng:

```text
 1000 | 2.000 ms
 2000 | 4.000 ms | x2.0
 4000 | 8.000 ms | x2.0
 8000 | 16.000 ms | x2.0
```

Giải thích: Mỗi kích thước chạy 5 lần và đều có một lần NOISE bằng 0. Vì vậy, chương trình giữ lần thứ 2 có thời gian nhỏ nhất.

## 6. Vì sao truyền đồng hồ vào hàm

Truyền `clock` vào hàm giúp thay thế đồng hồ thật bằng đồng hồ giả lập khi kiểm thử.

Lợi ích:

- Khi chạy thực tế có thể dùng `time.perf_counter`.
- Khi kiểm thử có thể dùng `SimClock.now`.
- Kết quả ổn định, không phụ thuộc tốc độ máy tính.
- Dễ kiểm tra tính đúng đắn của hàm đo hiệu năng.

## 7. Bộ dữ liệu thử

| Tình huống | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `repeat = 1` | Chạy một lần, trả thời gian của lần đó | Đúng |
| `sizes` rỗng | Trả về `[]` | Đúng |
| Lần chậm nhất nằm đầu | Giữ lần có thời gian nhỏ nhất ở phía sau | Đúng |
| Lần chậm nhất nằm cuối | Giữ lần có thời gian nhỏ nhất ở phía trước | Đúng |
| `make_input` rất chậm | Không tính thời gian tạo dữ liệu | Đúng |
