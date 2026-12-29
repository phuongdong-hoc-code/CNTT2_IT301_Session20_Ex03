# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh mục** | Chọn `1` (str) | Danh sách đánh số từ 1 + `Có <n> sản phẩm` | Danh mục rỗng: `Có 0 sản phẩm` |
| **2. Lọc theo giá** | Chọn `2`, cách lọc `1-4`, mức giá (str) | Danh sách lọc + `Có <n> sản phẩm` | Khoảng ngược: `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; Lựa chọn sai: `Lỗi: Lựa chọn lọc phải từ 1 đến 4`; Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| **3. Gợi ý theo ngân sách** | Chọn `3`, ngân sách (str) | `Vừa túi tiền nhất: ...` và `Rẻ nhất vượt ngân sách: ...` | Hai đầu / rỗng: `không có` ở nhánh tương ứng; Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| **4. Thêm sản phẩm** | Chọn `4`, giá, mã, tên (str) | `Đã thêm <mã> ở vị trí <i>` (từ 1) | Trùng mã: `Lỗi: Mã sản phẩm đã có: <mã>`; Mã sai: `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`; Tên sai: `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| **5. Thoát** | Chọn `5` (str) | `Danh mục có <n> sản phẩm. Tạm biệt!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `catalog = make_catalog()` và `codes = {row[1] for row in catalog}`.
2. Vòng lặp menu chính (`1-5`):
   - `1`: gọi `show_rows(catalog)`.
   - `2`: gọi `filter_menu(catalog)` trong khối `try/except ValueError`.
   - `3`: đọc ngân sách, gọi `suggest(catalog, budget)`, in 2 dòng gợi ý.
   - `4`: đọc giá, mã, tên, gọi `add_product(...)`, in `Đã thêm <mã> ở vị trí <pos + 1>`.
   - `5`: in tổng số sản phẩm và `break`.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

- Vì sao tuple `(giá,)` đứng trước mọi sản phẩm `(giá, mã, tên)` cùng giá: trong Python, so sánh tuple theo từng phần tử; tuple ngắn hơn là nhỏ hơn khi các phần tử đầu bằng nhau, nên `(p,) < (p, "NK1000", ...)`.
- Các mốc truy vấn dùng `bisect_left`:
  - `in_range(low, high)`: `left = bisect_left(catalog, (low,))`, `right = bisect_left(catalog, (high + 1,))`, lát cắt `catalog[left:right]`.
  - `below(price)`: `catalog[:bisect_left(catalog, (price,))]`.
  - `at_least(price)`: `catalog[bisect_left(catalog, (price,)):]`.
  - `suggest(budget)`: `idx = bisect_left(catalog, (budget + 1,))` → `best = catalog[idx - 1]` (nếu `idx > 0`), `nxt = catalog[idx]` (nếu `idx < len(catalog)`).

| Mốc giá | Tuple tìm kiếm | Vị trí `bisect_left` trên `make_catalog()` (len = 8) |
|---|---|---|
| `3.990.000` | `(3990000,)` | `1` |
| `4.000.000` | `(4000000,)` | `3` |
| `8.990.000` | `(8990000,)` | `4` |
| `9.000.000` | `(9000000,)` | `6` |

## 4. Mốc "giá đến + 1"

- Dùng `(high + 1,)` với `bisect_left` giúp lấy vị trí ngay **sau** toàn bộ sản phẩm có giá `<= high`, nên khoảng `[low, high]` bao gồm cả hai đầu.
- `bisect_right(catalog, (high,))` sai vì `catalog` chứa tuple 3 phần tử `(giá, mã, tên)`, không có phần tử nào bằng `(high,)`; ngoài ra nếu so sánh `(high, "ZZZZ")` vẫn phụ thuộc mã sản phẩm và không tổng quát bằng mốc giá `high + 1`.

## 5. Big-O

- Truy vấn (`in_range`, `below`, `at_least`, `suggest`): tìm mốc $O(\log n)$, lát cắt trả về $O(k)$ với $k$ là số phần tử kết quả.
- Thêm sản phẩm (`add_product`): `bisect_left` tốn $O(\log n)$, nhưng `catalog.insert(pos, entry)` dịch chuyển phần tử nên tổng thể $O(n)$.