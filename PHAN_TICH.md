# Bài 10 · Hàng chờ đơn GrabFood

Bản tham khảo có hỗ trợ AI dành cho việc ôn tập. Đề yêu cầu bài nộp ở mức AI-0.

## 1. Đầu vào và đầu ra

| Thao tác | Đầu vào | Kết quả và trường hợp biên |
|---|---|---|
| `KitchenQueue(capacity)` | Số nguyên dương | Tạo hàng rỗng có đúng số ô yêu cầu. Sức chứa sai báo `ValueError("Sức chứa phải là số nguyên dương")`. |
| `enqueue(code)` | Mã đơn, ví dụ chuỗi hoặc số nguyên | Trả `True` khi thêm được. Nếu đầy, trả `False` và giữ nguyên hàng. |
| `dequeue()` | Không có | Trả mã đầu hàng và đặt ô cũ thành `None`. Nếu rỗng, trả `None`. |
| `peek()` | Không có | Trả mã đầu hàng và giữ nguyên hàng. Nếu rỗng, trả `None`. |
| `size()` | Không có | Trả số đơn đang đợi. Hàng rỗng cho 0. |
| `is_full()` | Không có | Trả `True` nếu tất cả chỗ đã dùng, ngược lại trả `False`. |
| `to_list()` | Không có | Trả list thứ tự từ đầu đến cuối. Hàng rỗng cho `[]`. |

## 2. Các ô dùng lại theo vòng

`_head` là chỉ số ô đầu hàng. `_size` là số đơn đang chờ. Sức chứa lấy từ độ dài cố định của `_data`. Với ba ô, thứ tự được lưu như sau:

| Bước | Ô 0 | Ô 1 | Ô 2 | Đầu hàng | Số đơn | Thứ tự phục vụ |
|---|---|---|---|---:|---:|---|
| Tạo hàng | None | None | None | 0 | 0 | Rỗng |
| Thêm A | A | None | None | 0 | 1 | A |
| Thêm B | A | B | None | 0 | 2 | A, B |
| Thêm C | A | B | C | 0 | 3 | A, B, C |
| Lấy A | None | B | C | 1 | 2 | B, C |
| Lấy B | None | None | C | 2 | 1 | C |
| Thêm D | D | None | C | 2 | 2 | C, D |
| Thêm E | D | E | C | 2 | 3 | C, D, E |

## 3. Vị trí ghi và vị trí lấy

Khi còn chỗ, đơn mới ghi tại `(_head + _size) % capacity`. Sau khi lấy đơn, đầu hàng chuyển đến `(_head + 1) % capacity`. Phép chia lấy dư đưa vị trí về ô 0 khi vượt ô cuối, nên chỉ cần đọc hoặc ghi đúng một ô cho mỗi lần thêm hoặc lấy.

## 4. Chi phí dịch và khả năng mở rộng

Nếu trước mỗi lần lấy, hàng 50 chỗ đều đầy, `pop(0)` dịch 49 tham chiếu. Với 200.000 lần lấy, tổng là 9.800.000 lần dịch. Đây là trường hợp xấu nhất. Với kịch bản chạy mẫu, có 199.960 lần lấy và mỗi lần lấy có 41 đơn trước khi lấy, nên tương ứng 7.998.400 lần dịch nếu dùng `pop(0)`. Hàng chờ vòng dịch 0 tham chiếu trong cả hai trường hợp.

Nếu có yêu cầu mở rộng sau này, chép đơn thứ `i` theo thứ tự phục vụ từ ô cũ `(_head + i) % capacity` sang ô mới `i`, với `i` từ 0 đến `_size - 1`. Đặt `_head = 0` sau khi chuyển. Ví dụ vùng vật lý `[D, E, C]` với đầu hàng ở ô 2 sẽ được chép theo thứ tự C, D, E.

## 5. Kiểm thử

| Dữ liệu | Mong đợi | Chạy thực tế |
|---|---|---|
| Hai ô, thêm A, B, C | True, True, False, hàng còn A, B | True, True, False, hàng còn A, B |
| Lấy A, B rồi lấy và xem đầu hàng rỗng | A, B, None, None | A, B, None, None |
| Ba ô, thêm A, B, C, lấy A, B, thêm D, E | Hàng C, D, E, vùng vật lý D, E, C | Hàng C, D, E, vùng vật lý D, E, C |
| Lấy nốt C, D, E | Ba ô đều None | `[None, None, None]` |
| Một ô, lặp thêm, thử thêm khi đầy, rồi lấy với X, Y, Z | Mỗi lượt được True, False, đúng mã vừa thêm | `[(True, False, 'X'), (True, False, 'Y'), (True, False, 'Z')]` |
| Sức chứa 0, -1, 1.5, chuỗi “3” và True | Cả năm báo đúng ValueError | Cả năm báo đúng ValueError |
| 50 ô, thêm 200.000 đơn và lấy khi có trên 40 đơn | Đã lấy 199.960, còn 40, đầu là 199960, dưới 1 giây | Đã lấy 199.960, còn 40, đầu là 199960, đo được 0,136 giây |

- `python -B hang_cho_vong.py` in đúng năm dòng mẫu, đơn đầu hàng cuối cùng là `GF199960`.
- `python -B -m pytest -q -p no:cacheprovider` đạt 8/8 test của giảng viên, gồm ca giới hạn 1 giây, ca kiểm tra vùng cố định và ca giải phóng tham chiếu.

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ tạm ngoài vùng lưu trữ |
|---|---|---|
| `enqueue` | O(1) | O(1) |
| `dequeue` | O(1) | O(1) |
| `peek` | O(1) | O(1) |
| `size` | O(1) | O(1) |
| `is_full` | O(1) | O(1) |
| `to_list` | O(k) | O(k) cho kết quả với k đơn đang chờ |

Khởi tạo mất O(capacity) thời gian và O(capacity) bộ nhớ để cấp đúng số ô.
