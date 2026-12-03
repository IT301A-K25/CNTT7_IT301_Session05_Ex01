# Phân tích lỗi: bảng giá cước theo km

## 1. last() với bảng 4 mức

- Với bảng 4 mức (`size() == 4`), `last()` gọi `self.get(self.size())`, tức là `self.get(4)`.
- Theo đặc tả, chỉ số hợp lệ là từ `0` đến `size() - 1` (tức `0` đến `3`), nên chỉ số `4` **không hợp lệ**.
- **Cách sửa:** đổi `last()` thành `return self.get(self.size() - 1)`.

## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

Điều kiện hiện tại `if i < 0 or i > self.size():` cho qua các chỉ số từ `0` đến `self.size()` (tức `0, 1, 2, 3, 4` với bảng 4 mức). So với đặc tả, chỉ số `self.size()` (bằng `4`) bị cho qua sai.

| Chỉ số | Đặc tả | _check của mã hiện tại |
|---|---|---|
| -1 | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` |
| 3 | Hợp lệ | Hợp lệ |
| 4 | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Cho qua sai |

Vì `i = 4` bị `_check(4)` cho qua, hàm `get(4)` chạy tiếp xuống `return self._data[4]`. Danh sách `self._data` chỉ có 4 phần tử (chỉ số `0..3`), nên Python tự ném lỗi `IndexError: list index out of range` thay vì thông báo của đặc tả.

**Cách sửa:** đổi điều kiện trong `_check` thành `if i < 0 or i >= self.size():`.

## 3. _data và size() sau set(1, 11000)

- Với mã hiện tại (trên bảng `[12000, 10000, 9000, 8000]`):
  - `_data` trở thành `[12000, 11000, 10000, 9000, 8000]`
  - `size()` trở thành `5`
- **Nguyên nhân:** `set` dùng `self._data.insert(i, value)` thay vì gán trực tiếp `self._data[i] = value`.
- Với `n = 4` và `i = 1`, `insert(1, 11000)` phải dịch `n - i = 4 - 1 = 3` tham chiếu (`10000`, `9000`, `8000`) sang phải một vị trí. Độ phức tạp là **$O(n)$**.

## 4. Big-O sau khi sửa

| Thao tác | Big-O |
|---|---|
| get | $O(1)$ |
| set | $O(1)$ |
| size | $O(1)$ |
| last | $O(1)$ |

## 5. Vì sao không đọc thẳng _data

- Vi phạm tính đóng gói và nguyên tắc của ADT: mã bên ngoài phụ thuộc vào cấu trúc lưu trữ nội bộ (`list`) thay vì đặc tả giao diện (`get`, `set`, `size`, `last`).
- Nếu sau này `FareTable` đổi cách lưu trữ bên trong (ví dụ dùng `dict`, mảng khác, hoặc đổi cấu trúc dữ liệu) hoặc thêm logic kiểm tra/biến đổi khi đọc, mọi màn hình đọc thẳng `table._data[-1]` sẽ bị lỗi hoặc sai dữ liệu.
- Nếu bảng rỗng (`size() == 0`), `table._data[-1]` cũng không đi qua kiểm tra hợp lệ của ADT.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Bảng 1 mức: `FareTable([15000])`, gọi `last()`, `size()` | `last() == 15000`, `size() == 1` | Đạt (`15000`, `1`) |
| Chỉ số bằng `size()`: `FareTable([12000, 10000, 9000, 8000])`, gọi `get(4)`, `set(4, 1000)` | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đạt (ném đúng `IndexError` với thông báo đặc tả) |
| Chỉ số âm: `FareTable([12000, 10000, 9000, 8000])`, gọi `get(-1)` | Báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đạt (ném đúng `IndexError` với thông báo đặc tả) |
| Sửa giá mức cuối: `t = FareTable([12000, 10000, 9000, 8000])`, gọi `t.set(3, 7500)` | `t.last() == 7500`, `t.size() == 4` | Đạt (`7500`, `4`) |
