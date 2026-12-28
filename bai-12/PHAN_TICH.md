# Phân tích và thiết kế: hàng chờ giao theo giờ hẹn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add` | `queue: list`, `time: str`, `code: str` | `int` (vị trí đã chèn) | Trùng `(time, code)`: `Đơn đã có trong hàng chờ: <code>`; cùng giờ xếp theo mã |
| `cancel` | `queue: list`, `time: str`, `code: str` | `True` (đã xóa) | Không có / sai giờ / rỗng: `False`, không xóa nhầm |
| `pop_due` | `queue: list`, `now: str` | `list[str]` (mã đơn đến hạn trước `now`) | `now` sớm hơn mọi đơn: `[]`; đúng giờ `now` giữ lại |

## 2. Vị trí chèn và vị trí tìm thấy trong cancel

`bisect_left(queue, item)` trả về **vị trí chèn** đầu tiên để giữ thứ tự tăng dần, không bảo đảm `item` tồn tại ở đó (nếu không có, `pos` trỏ sang phần tử lớn hơn kế tiếp hoặc `len(queue)`). Vì vậy phải kiểm tra `pos < len(queue) and queue[pos] == item`.

Chạy tay `cancel(queue, "10:00", "GH209")` trên `[('08:30', 'GH201'), ('09:00', 'GH203'), ('09:00', 'GH205'), ('10:15', 'GH209')]`: `pos = 3`, `queue[3]` là `('10:15', 'GH209') != ('10:00', 'GH209')` -> trả `False`, không xóa.

## 3. Mẹo (now,)

Tuple 1 phần tử `("09:00",)` luôn nhỏ hơn mọi tuple `("09:00", mã)` vì độ dài ngắn hơn khi phần tử đầu bằng nhau, nên `bisect_left(queue, ("09:00",))` đúng là số phần tử có giờ `< "09:00"` (trên kịch bản: `1`). So với `("09:00", "")`, mã rỗng `""` vẫn nhỏ hơn mã `"GH..."` ở đa số trường hợp, nhưng `("09:00",)` chính xác về mặt ngữ nghĩa biên tuple mà không phụ thuộc miền giá trị của `code`.

## 4. Thiết kế từng hàm và lưu đồ add

- `add`: B1 tạo `item = (time, code)` -> B2 `pos = bisect_left(queue, item)` -> B3 nếu `pos < len(queue) and queue[pos] == item` trả thông báo -> B4 `queue.insert(pos, item)` và trả `pos`.
- `cancel`: B1 `pos = bisect_left(queue, (time, code))` -> B2 nếu khớp thì `del queue[pos]` và trả `True`, else trả `False`.
- `pop_due`: B1 `cut = bisect_left(queue, (now,))` -> B2 lấy mã từ `queue[:cut]` -> B3 `del queue[:cut]` -> B4 trả mã.

Lưu đồ `add`:
`[Bắt đầu] -> [pos = bisect_left] -> [queue[pos] == item?] --Yes--> [Trả thông báo]`
`                                        --No--> [insert(pos, item)] -> [Trả pos]`

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Thêm `("09:00", "GH205")` vào `[]` | `0` | Khớp |
| Thêm trùng `("09:00", "GH203")` | `Đơn đã có trong hàng chờ: GH203` | Khớp |
| Hủy `("10:00", "GH209")` (sai giờ) | `False` | Khớp |
| Hủy trên `[]` | `False` | Khớp |
| `pop_due(q, "09:00")` trên kịch bản | `["GH201"]` | Khớp |
| 50.000 thao tác ngẫu nhiên (seed 19) | `< 2s`, khớp `sorted(model)` | Khớp (~1.05s) |

## 6. Độ phức tạp

- Tìm vị trí (`bisect_left`): `O(log n)`.
- Chèn (`insert`) / xóa (`del queue[pos]` hoặc `del queue[:cut]`): `O(n)` do dời các phần tử phía sau trong `list`.
- So với cách cũ `append` rồi `sort()` (`O(n log n)` mỗi lần thêm), `bisect_left` + `insert`/`del` tránh xếp lại toàn bộ sau mỗi thao tác và đạt ~1.05s cho 50.000 thao tác.