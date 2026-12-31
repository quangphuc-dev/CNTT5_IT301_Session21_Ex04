# Phân tích và thiết kế: nhập lô mã đơn giao hàng của Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mã đã nhập | Chọn `1` (`str`) | In danh sách đánh số từ 1: `<st>. <mã>`, cuối cùng in `Có <n> mã` | Không sửa dữ liệu gốc (`stock` giữ nguyên thứ tự nhập) |
| 2. Kiểm tra lô | Chọn `2` (`str`), nhập chuỗi các mã cách nhau bằng dấu phẩy (`str`) | - Không lặp: `Lô <n> mã: không có mã lặp`<br>- Có lặp: `Lô <n> mã: mã thứ <j> lặp lại mã thứ <i> (<mã>)` | - Chuẩn hóa chữ hoa/khoảng trắng (ví dụ `ah000201` -> `AH000201`)<br>- Lô có nhiều lần lặp: báo lần lặp **đầu tiên** gặp khi duyệt từ trái sang<br>- Lô rỗng / chỉ dấu phẩy: `Lỗi: Lô không có mã nào`<br>- Mã sai định dạng (ví dụ `AH12`, `BX000201`): `Lỗi: Mã đơn không hợp lệ: <mã>` |
| 3. Nhập lô | Chọn `3` (`str`), nhập chuỗi các mã cách nhau bằng dấu phẩy (`str`) | `Đã nhập <số thêm> mã, bỏ <số bỏ> mã trùng`<br>Nếu có mã bị bỏ thì in thêm: `Mã bị bỏ: <danh sách cách nhau ", ">` | - Bỏ cả mã đã có sẵn trong hệ thống và mã lặp lại mã đứng trước trong chính lô đó<br>- Đồng bộ `stock`, `known` và `positions`<br>- Lô rỗng hoặc có mã sai định dạng: in `Lỗi: <thông báo>` |
| 4. Tra một mã | Chọn `4` (`str`), nhập một mã đơn (`str`) | - Tìm thấy: `Mã <mã> ở vị trí <vị trí>`<br>- Không thấy: `Chưa có mã <mã>` | - Tra bằng từ điển `positions` ($O(1)$), không duyệt `list`<br>- Chuẩn hóa khoảng trắng và chữ hoa trước khi tra<br>- Mã sai định dạng (ví dụ `202`): `Lỗi: Mã đơn không hợp lệ: 202` |
| 5. Thoát | Chọn `5` (`str`) | `Hệ thống có <n> mã. Tạm biệt!` và kết thúc vòng lặp | - Chọn ngoài `1..5` (ví dụ `0`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và in lại menu |

## 2. Luồng chương trình

1. Khởi tạo dữ liệu song song:
   - `stock = make_stock()` (list giữ thứ tự nhập)
   - `known = set(stock)` (tập hợp kiểm tra tồn tại trong $O(1)$)
   - `positions = {code: idx for idx, code in enumerate(stock, 1)}` (từ điển ánh xạ mã -> vị trí từ 1)
2. Lặp vô hạn (`while True`):
   - Gọi `show_menu()`.
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: duyệt `enumerate(stock, 1)`, in `<idx>. <code>`, sau đó in `Có <len(stock)> mã`.
   - Nếu `choice == "2"`: đọc chuỗi lô, gọi `parse_batch(raw)` rồi `first_duplicate(codes)`; in kết quả không lặp hoặc vị trí lần lặp đầu tiên; bắt `ValueError` in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: đọc chuỗi lô, gọi `parse_batch(raw)`, lưu `start_len = len(stock)`, gọi `import_batch(stock, known, codes)`, cập nhật `positions` cho các mã mới thêm từ `start_len` đến `len(stock) - 1`; in số mã đã nhập/bỏ và danh sách mã bị bỏ (nếu có); bắt `ValueError` in `Lỗi: <thông báo>`.
   - Nếu `choice == "4"`: đọc mã đơn, gọi `position_of(positions, raw)`; in vị trí hoặc `Chưa có mã <code>`; bắt `ValueError` in `Lỗi: <thông báo>`.
   - Nếu `choice == "5"`: in `Hệ thống có <len(stock)> mã. Tạm biệt!` rồi `break`.
   - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Các bước của `first_duplicate` và chạy tay

**Các bước của `first_duplicate(codes)`:**
- **B1:** Khởi tạo từ điển rỗng `seen = {}` (lưu `mã -> vị trí xuất hiện đầu tiên`, tính từ 1).
- **B2:** Duyệt `index, code` trong `enumerate(codes, 1)` từ trái sang phải:
  - Nếu `code` đã có trong `seen`: trả về `(seen[code], index)` và dừng ngay.
  - Nếu chưa có: lưu `seen[code] = index`.
- **B3:** Hết vòng lặp không gặp mã trùng, trả về `None`.

**Bảng chạy tay với `["AH000201", "AH000202", "AH000203", "AH000202", "AH000201"]`:**

| `index` | `code` | Có trong `seen`? | Hành động |
|---|---|---|---|
| 1 | `AH000201` | Chưa | `seen["AH000201"] = 1` |
| 2 | `AH000202` | Chưa | `seen["AH000202"] = 2` |
| 3 | `AH000203` | Chưa | `seen["AH000203"] = 3` |
| 4 | `AH000202` | **Có** (`seen["AH000202"] = 2`) | Tr