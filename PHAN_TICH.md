# Phân tích lỗi: xếp giá vé bằng Merge sort

## 1. Cây chia của mã hiện tại

List ban đầu: `[290, 250, 310, 250, 275, 330, 265]`.

Mã cũ dùng `a[mid + 1:]`, nên bỏ phần tử tại vị trí `mid` ở mỗi lần chia:

```text
                         [290,250,310,250,275,330,265]
                                  mid = 3
                         /                       \
                 [290,250,310]              [275,330,265]
                    mid = 1                      mid = 1
                  /       \                    /       \
              [290]      [310]              [275]     [265]
```

- Lần chia list 7 phần tử: bỏ giá 250 ở index 3.
- Chia nửa trái `[290,250,310]`: bỏ giá 250 ở index 1 của nửa này.
- Chia nửa phải `[275,330,265]`: bỏ giá 330 ở index 1 của nửa này.

Vì vậy kết quả còn `[265, 275, 290, 310]`, chỉ có 4 phần tử.

## 2. Lỗi làm mất phần tử

Dòng gây lỗi:

```python
right = merge_sort(a[mid + 1:])
```

Phải lấy nửa phải bắt đầu từ `mid`, tức `a[mid:]`. Cách chia cũ vi phạm B3 vì hai nửa không chứa đủ toàn bộ phần tử của list ban đầu.

List một phần tử không bị ảnh hưởng vì điều kiện `len(a) == 1` trả về ngay trước khi chạy hai dòng chia list.

## 3. Lỗi với tuyến chưa mở bán

Với `merge_sort([])`, ba lần gọi đầu tiên của mã cũ:

| Lần gọi | len(a) | mid | Nửa trái | Nửa phải |
|---|---:|---:|---|---|
| 1 | 0 | 0 | [] | [] |
| 2 | 0 | 0 | [] | [] |
| 3 | 0 | 0 | [] | [] |

Câu hỏi kiểm tra đệ quy:
- Cơ sở đúng? Không, vì điều kiện `len(a) == 1` không nhận list rỗng.
- Ghép đúng? Không thể đảm bảo, vì bước chia đã làm mất phần tử.
- Mỗi lời gọi tiến về cơ sở? Không, vì list rỗng tiếp tục gọi `merge_sort([])`.

## 4. Đầu vào khác gọi đệ quy mãi

List hai phần tử cũng gây đệ quy vô hạn. Ví dụ `[2, 1]` có `mid = 1`:
- Nửa trái: `a[:1] = [2]`.
- Nửa phải theo code cũ: `a[2:] = []`.

Lời gọi với nửa phải là list rỗng nên lặp vô hạn. Điều này xảy ra với mọi list hai phần tử theo cách chia cũ.

## 5. Cây chia và các lần trộn sau khi sửa

Sau khi dùng `a[:mid]` và `a[mid:]`, cây chia là:

```text
                         [290,250,310,250,275,330,265]
                                  mid = 3
                         /                       \
                 [290,250,310]              [250,275,330,265]
                    mid = 1                      mid = 2
                  /       \                    /          \
              [290]     [250,310]         [250,275]     [330,265]
                         /    \             /    \        /    \
                      [250] [310]        [250] [275]   [330] [265]
```

Các lần trộn và số phép so sánh điều kiện `left[i] <= right[j]`:

| Lần | Hai list được trộn | Kết quả | Số phép so sánh |
|---|---|---|---:|
| 1 | [250], [310] | [250, 310] | 1 |
| 2 | [290], [250, 310] | [250, 290, 310] | 2 |
| 3 | [250], [275] | [250, 275] | 1 |
| 4 | [330], [265] | [265, 330] | 1 |
| 5 | [250, 275], [265, 330] | [250, 265, 275, 330] | 3 |
| 6 | [250, 290, 310], [250, 265, 275, 330] | [250, 250, 265, 275, 290, 310, 330] | 6 |
| | **Tổng** | | **14** |

Tổng cộng 14 phép so sánh. Các phần tử còn dư được nối bằng `extend()`, không phát sinh phép so sánh giữa hai đầu list.

## 6. Vì sao trả về a[:]?

`a[:]` tạo một list mới có cùng phần tử, còn `return a` trả về chính đối tượng list đầu vào.

Ví dụ:

```python
a = [250]
b = a
c = a[:]
b.append(300)

print(a)  # [250, 300]
print(c)  # [250]
```

Do đó dùng `a[:]` để kết quả là list mới, không dùng chung đối tượng với list gốc.

## 7. Độ sâu đệ quy

Tính theo số mức gọi hàm từ lần gọi đầu tiên đến list có tối đa một phần tử:

`D(n) = ceil(log2(n)) + 1`.

- Với n = 7: `ceil(log2(7)) + 1 = 4` mức.
- Với n = 4.000: `ceil(log2(4000)) + 1 = 13` mức.

Nếu tính số cạnh từ nút gốc đến nút lá thì tương ứng là 3 và 12.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `[]` | `[]` |
| `[250]` | `[250]` | `[250]` |
| `[300, 200]` | `[200, 300]` | `[200, 300]` |
| `[290, 250, 310, 250]` | `[250, 250, 290, 310]` | `[250, 250, 290, 310]` |

Đã đối chiếu các trường hợp trên bằng cách chạy hàm đã sửa. Bộ test tự động của đề được chạy riêng bằng lệnh `pytest -q`.

## Kết luận

Nguyên nhân lỗi nằm trong `merge_sort`, không phải hàm `merge`. Sửa điều kiện cơ sở thành `len(a) <= 1` để xử lý list rỗng và sửa nửa phải thành `a[mid:]` để không bỏ sót phần tử. Hàm sau sửa trả list mới, giữ nguyên list đầu vào và sắp xếp tăng dần.
