# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách | Chọn `1`, chọn cách xem (`1` hoặc `2`), nếu `2` nhập vị trí bắt đầu (`str`) | Cách 1: `to_text()` và `Tổng: <n> khách`. Cách 2: tối đa 3 dòng `<vị trí>. <mã>` (trang cuối có thể < 3 khách) | Menu phụ sai: `Lựa chọn không hợp lệ.`; danh sách trống: `Lỗi: Danh sách đặt cọc đang trống`; vị trí sai: `Lỗi: Vị trí phải là số nguyên` / `Lỗi: Vị trí phải từ 1 đến <n>` |
| 2. Khách đặt cọc | Chọn `2`, mã khách (`str`) | `Đã nhận cọc của <mã>, vị trí <n>.` | Sai dạng: `Lỗi: Mã khách phải có dạng KH và 3 chữ số`; trùng mã: `Lỗi: Khách <mã> đã có trong danh sách` |
| 3. Chèn khách ưu tiên | Chọn `3`, mã khách (`str`), vị trí `1..n+1` (`str`) | `Đã chèn <mã> vào vị trí <k>.` | Kiểm tra mã trước (sai dạng / trùng), sau đó kiểm tra vị trí (`Vị trí phải là số nguyên` hoặc `Vị trí phải từ 1 đến <n+1>`) |
| 4. Hủy suất theo vị trí | Chọn `4`, vị trí `1..n` (`str`) | `Đã hủy suất của <mã> (vị trí <k>).` | Danh sách trống: `Lỗi: Danh sách đặt cọc đang trống`; vị trí sai: `Lỗi: Vị trí phải là số nguyên` / `Lỗi: Vị trí phải từ 1 đến <n>` |
| 5. Thoát | Chọn `5` (`str`) | `Đã lưu danh sách đặt cọc. Tạm biệt!` và dừng | Nhập lựa chọn ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `customers = make_list()` (`KH101` đến `KH105`).
2. Lặp vô hạn:
   - In menu `show_menu()`, đọc `choice = input(...).strip()`.
   - `choice == "1"`: in menu phụ; nếu `"1"` in `to_text()` và `Tổng: <n> khách`; nếu `"2"` đọc vị trí, gọi `page(customers, start_text)` trong `try...except ValueError` để in từng dòng `<pos>. <code>`; khác báo `Lựa chọn không hợp lệ.`.
   - `choice == "2"`: đọc mã, gọi `deposit(customers, text)` (`check_code` rồi `add_last`), in `Đã nhận cọc của <code>, vị trí <pos>.`.
   - `choice == "3"`: đọc mã và vị trí, gọi `prioritize(customers, text, pos_text)` (`check_code` trước, `parse_position(..., n + 1)` sau, rồi `insert_at(pos - 1, code)`), in `Đã chèn <code> vào vị trí <pos>.`.
   - `choice == "4"`: đọc vị trí, gọi `cancel_at(customers, pos_text)` (kiểm tra rỗng, `parse_position(..., n)`, `remove_at(pos - 1)`), in `Đã hủy suất của <code> (vị trí <pos>).`.
   - `choice == "5"`: in `Đã lưu danh sách đặt cọc. Tạm biệt!` và `break`.
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.
   - Mọi `ValueError` từ hàm nghiệp vụ đều được bắt và in `Lỗi: <thông báo>`.

## 3. Sơ đồ con trỏ khi chèn, hủy

### Chèn vào vị trí 1 (`index = 0`, thêm `KH200` vào đầu)
- Node mới `KH200` đổi `next` trỏ tới `head` cũ (`KH101`).
- **Đổi `head`** sang `KH200` (nếu danh sách đang rỗng thì **đổi cả `tail`** sang `KH200`).

```text
Trước: head -> [KH101] -> [KH102] -> ... -> tail
Sau:   head -> [KH200] -> [KH101] -> [KH102] -> ... -> tail
```

### Chèn vào giữa (vị trí `k`, đứng sau `prev` ở chỉ số `k - 2`)
- Node mới `X` đặt `X.next = prev.next`.
- Node `prev` đổi `prev.next = X`. `head` và `tail` không đổi.

### Chèn vào vị trí `n + 1` (`index = n`, thêm `KH201` vào cuối)
- `prev` là `tail` cũ; `prev` đổi `prev.next = KH201`, `KH201.next = None`.
- **Đổi `tail`** sang `KH201`.

```text
Trước: ... -> [KH105](tail) -> None
Sau:   ... -> [KH105] -> [KH201](tail) -> None
```

### Hủy vị trí `n` (`index = n - 1`, xóa `tail`)
- Đi tới `prev` đứng ngay trước `tail`.
- `prev` đổi `prev.next = None`.
- **Đổi `tail`** lùi về `prev` (nếu danh sách chỉ có 1 node thì **cả `head` và `tail` về `None`**).

```text
Trước: ... -> [KH106] -> [KH201](tail) -> None
Sau:   ... -> [KH106](tail) -> None
```

## 4. Số node đi qua và Big-O

Gọi $n$ là số khách hiện có, vị trí người dùng là $k$ ($1 \le k \le n$, hoặc $k = n + 1$ khi chèn cuối):

| Phương thức | Số node đi qua (vị trí `k`) | Big-O |
|---|---|---|
| `get(index)` | `index + 1` node ($k$ node) | $O(n)$ |
| `insert_at(index, value)` | Vị trí `1` (`index = 0`): `0` node ($O(1)$); vị trí `k > 1`: `k - 1` node để tới `prev` | $O(n)$ (trường hợp đầu là $O(1)$) |
| `remove_at(index)` | Vị trí `1` (`index = 0`): `1` node (`head`, $O(1)$); vị trí `k > 1`: `k - 1` node để tới `prev` | $O(n)$ (trường hợp đầu là $O(1)$) |
| `page(customers, start_text)` | `start - 1` node để tới đầu trang + tối đa `PAGE_SIZE = 3` node | $O(n)$ |

## 5. So với list Python

Khi **chèn ở vị trí 1 (đầu danh sách)**:
- **Danh sách liên kết đơn (`PreorderList`):** Chỉ tạo 1 node mới, gán `node.next = head` và dời `head = node` (cùng `tail` nếu rỗng). Tốn **$O(1)$**, không phải dịch chuyển bất kỳ phần tử nào.
- **List Python (`list.insert(0, x)`):** Phải dịch toàn bộ $n$ phần tử hiện có sang phải 1 ô trong mảng động liên tiếp. Tốn **$O(n)$**.
