# Phân tích lỗi: tra đơn của khách GHN

## 1. Chạy tay `insert_position(keys, "KH03")` của mã hiện tại

Dữ liệu:

```python
keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]
```

Mã cũ kiểm tra `keys[mid] == target` rồi trả về ngay.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 7 (khởi tạo) | Bằng target nên `return 3` ngay |

Kết quả mã cũ là **3**. Kết quả đúng phải là **1**, vì chỉ số nhỏ nhất có `keys[i] >= "KH03"` là 1.

## 2. Dòng làm khách KH03 thiếu hai đơn

Dòng gây lỗi:

```python
if keys[mid] == target:
    return mid
```

Dòng này dừng ngay khi gặp một phần tử bằng target, không bảo đảm đó là phần tử đầu tiên trong nhóm trùng nhau. Nó trái với bước B3 của thuật toán vị trí chèn: khi `keys[mid] >= target`, phải lưu `ket_qua = mid` rồi tiếp tục tìm bên trái bằng `hi = mid - 1`.

Khách KH01 vẫn đúng vì chỉ có một đơn. Khi tìm thấy KH01 tại chỉ số 0 thì đó cũng chính là vị trí đầu tiên của nhóm KH01, nên trả về ngay không làm thiếu đơn.

## 3. Chạy tay `orders_of(orders, "KH07")` của mã hiện tại

Với `keys` như trên, hàm `insert_position` cũ trả về `i = 5`.

| Lần lặp | i | keys[i] | Thao tác |
|---|---:|---|---|
| 1 | 5 | KH07 | Thêm GH10160, tăng i thành 6 |
| 2 | 6 | KH07 | Thêm GH10194, tăng i thành 7 |
| 3 | 7 | Không tồn tại | Đọc `keys[7]` gây `IndexError` |

## 4. Nguyên nhân IndexError và điều kiện while đúng

Lỗi xuất hiện với khách có đơn ở cuối list vì sau khi đọc đơn cuối cùng, `i` tăng thành `len(keys)`. Nếu vẫn đọc `keys[i]`, chương trình truy cập chỉ số nằm ngoài danh sách.

Điều kiện đúng:

```python
while i < len(keys) and keys[i] == customer:
```

Python đánh giá `and` từ trái sang phải và dừng ngay khi vế trái sai. Vì vậy, khi `i == len(keys)`, vế `i < len(keys)` sai và Python không đọc `keys[i]`. Nếu đảo thứ tự thành `keys[i] == customer and i < len(keys)`, lỗi vẫn xảy ra vì `keys[i]` bị đọc trước.

## 5. Chạy tay `insert_position(keys, "KH03")` sau khi sửa

Bản sửa dùng điều kiện `keys[mid] >= target`: lưu vị trí hiện tại rồi tiếp tục tìm bên trái.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 3 | `>= target`, lưu 3; tìm trái, `hi = 2` |
| 2 | 0 | 2 | 1 | KH03 | 1 | `>= target`, lưu 1; tìm trái, `hi = 0` |
| 3 | 0 | 0 | 0 | KH01 | 1 | `< target`, tìm phải, `lo = 1` |
| Kết thúc | 1 | 0 | - | - | **1** | `lo > hi`, trả về 1 |

Kết quả sau sửa là **1**, đúng với vị trí đầu tiên của nhóm KH03.

## 6. Độ phức tạp của `orders_of`

Gọi `n` là số đơn và `k` là số đơn của khách cần tra:

- Tạo `keys = [o[0] for o in orders]`: O(n).
- Tìm vị trí đầu tiên bằng tìm kiếm nhị phân: O(log n).
- Đi sang phải lấy k đơn: O(k).

Vì vậy, tổng thời gian của hàm hiện tại là **O(n + log n + k) = O(n + k)**, tương đương O(n) trong trường hợp xấu nhất. So với duyệt toàn bộ list O(n), cách này có lợi ở phần lấy kết quả sau khi đã có `keys`; nhưng do phải tạo `keys` mới trong mỗi lần gọi nên tổng thể vẫn có bước O(n). Nếu lưu sẵn và tái sử dụng `keys`, thao tác tìm và lấy kết quả chỉ tốn **O(log n + k)**.

## 7. Đếm số đơn bằng hai lần tìm kiếm nhị phân

Dùng hai vị trí biên:

- `L`: vị trí đầu tiên có mã khách `>= customer` (lower bound).
- `R`: vị trí đầu tiên có mã khách `> customer` (upper bound).

Số đơn của khách là **`R - L`**. Cả hai lần tìm đều O(log n), nên tổng O(log n), không cần đi qua từng đơn trùng nhau.

## 8. Năm bộ dữ liệu thử

| Trường hợp | Orders | Khách tra | Kết quả mong đợi | Kết quả chạy sau sửa |
|---|---|---|---|---|
| List rỗng | `[]` | KH01 | `[]` | `[]` |
| Khách nhỏ hơn mọi mã | `[("KH02","A"), ("KH03","B")]` | KH01 | `[]` | `[]` |
| Khách lớn hơn mọi mã | `[("KH01","A"), ("KH03","B")]` | KH99 | `[]` | `[]` |
| Nhiều đơn ở giữa | `[("KH01","A"), ("KH03","B"), ("KH03","C"), ("KH03","D"), ("KH05","E")]` | KH03 | `["B", "C", "D"]` | `["B", "C", "D"]` |
| Nhiều đơn ở cuối | `[("KH01","A"), ("KH07","B"), ("KH07","C")]` | KH07 | `["B", "C"]` | `["B", "C"]` |

Kết quả chạy kịch bản chính sau sửa:

```text
KH03 -> ['GH10047', 'GH10052', 'GH10088']
KH01 -> ['GH10021']
KH04 -> []
KH07 -> ['GH10160', 'GH10194']
```
