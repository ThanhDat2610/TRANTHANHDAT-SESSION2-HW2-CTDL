# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem kho sách) | Không có (chọn `1` từ menu) | Lần lượt từng dòng `<stt>. <mã> \| <tên> \| tồn <số> \| <giá>`, cuối cùng là `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Kho rỗng: `Kho sách đang trống.` |
| 2 (Nhập sách) | `mã sách` (`str`). Nếu đã có: `số lượng nhập thêm` (`str`, chuyển thành `int > 0`). Nếu mã mới: `tên sách` (`str`), `giá bán` (`str` -> `int > 0`), `số lượng nhập` (`str` -> `int > 0`) | Mã đã có: in `Mã đã có: <tên> (tồn <n>).`, sau khi nhập số lượng hợp lệ in `Đã cộng thêm sách. Tồn mới: <m>.`. Mã mới: in `Đã thêm sách mới <MÃ>. Kho có <k> đầu sách.` | Mã trống: `Lỗi: Mã sách không được để trống`<br>Mã trùng (nếu gọi `add_book`): `Lỗi: Mã sách <MÃ> đã có trong kho`<br>Tên trống: `Lỗi: Tên sách không được để trống`<br>Giá sai (`0`, âm, thực, chữ, trống): `Lỗi: Giá bán phải là số nguyên dương`<br>Số lượng sai: `Lỗi: Số lượng phải là số nguyên dương` |
| 3 (Bán sách) | `mã sách` (`str`), `số lượng bán` (`str`, chuyển thành `int > 0`) | Trừ tồn kho và in `Đã bán. <tên> còn <n> cuốn.` (nếu bán hết thì còn `0 cuốn`) | Mã không tồn tại: `Lỗi: Mã sách <MÃ> không có trong kho`<br>Số lượng sai (`0`, âm, thực, chữ, trống): `Lỗi: Số lượng phải là số nguyên dương`<br>Bán quá tồn: `Lỗi: Không đủ sách: còn <n> cuốn` |
| 4 (Top 3 tồn nhiều nhất) | Không có (chọn `4` từ menu) | `Top 3 sách tồn nhiều nhất:` và tối đa 3 dòng `<stt>. <mã> \| <tên> \| tồn <số> \| <giá>` giảm dần theo tồn; tồn bằng nhau giữ thứ tự kho | Kho rỗng: `Kho sách đang trống.` |
| Menu | Lựa chọn `1`..`5` (`str`, bỏ khoảng trắng hai đầu) | `1`–`4` gọi chức năng tương ứng rồi quay lại menu; `5` in `Đã đóng sổ kho. Hẹn gặp lại!` và kết thúc | Ngoài `1`–`5` (chữ, số khác, rỗng): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `books = make_books()` (tạo bản sao độc lập từ `SAMPLE_BOOKS`).
2. Lặp vô hạn:
   - Gọi `show_menu()` in 5 lựa chọn.
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "5"`: in `Đã đóng sổ kho. Hẹn gặp lại!` và `break`.
   - Nếu `choice` thuộc `"1"`, `"2"`, `"3"`, `"4"`: gọi hàm menu tương ứng (`show_books`, `receive_menu`, `sell_menu`, `top_menu`).
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.
3. Trong `receive_menu(books)` và `sell_menu(books)`, mọi lỗi nhập liệu đều được hàm nghiệp vụ (`add_stock`, `add_book`, `sell_book`) ném ra `ValueError`; tầng CLI bắt ngoại lệ bằng `try ... except ValueError` để in `Lỗi: <thông báo>` mà không làm dừng chương trình hay biến đổi `books`.

Mã giả chức năng 2 và 3:

```text
HÀM nhap_sach(books):
    ĐỌC code
    book <- find_book(books, code)
    NẾU book != None:
        IN "Mã đã có: <tên> (tồn <n>)."
        ĐỌC qty_text
        THỬ add_stock(book, qty_text) -> IN tồn mới
        NẾU ValueError -> IN "Lỗi: <thông báo>"
    NGƯỢC LẠI:
        ĐỌC title, price_text, qty_text
        THỬ add_book(books, code, title, price_text, qty_text) -> IN xác nhận thêm mới
        NẾU ValueError -> IN "Lỗi: <thông báo>"

HÀM ban_sach(books):
    ĐỌC code, qty_text
    THỬ sell_book(books, code, qty_text) -> IN số cuốn còn lại
    NẾU ValueError -> IN "Lỗi: <thông báo>"
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không sắp xếp thẳng trên danh sách `books` (`books.sort(...)`):**
  Nếu dùng `books.sort(...)` (in-place), thứ tự ban đầu của các đầu sách trong kho (thứ tự mã / thứ tự nhập thêm vào cuối kho) sẽ bị xáo trộn vĩnh viễn sau khi nhân viên xem Top 3. Điều này làm chức năng 1 (Xem kho sách) hiển thị sai thứ tự quản lý gốc và vi phạm yêu cầu nghiệp vụ.
- **Bộ nhớ phụ theo `n` (số đầu sách):**
  Hàm `top_stock(books, k)` sử dụng `sorted(books, key=lambda book: book[2], reverse=True)[:k]`.
  - Hàm `sorted()` tạo một danh sách mới chứa `n` tham chiếu tới các đầu sách (không sao chép sâu dữ liệu bên trong mỗi đầu sách) cùng bộ nhớ tạm cho thuật toán Timsort, rồi cắt lấy tối đa `k` phần tử đầu.
  - Do đó, độ phức tạp bộ nhớ phụ là **$O(n)$** (với $n$ là số đầu sách trong kho).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1 — Xem kho sách | $O(n)$ | Duyệt qua toàn bộ $n$ đầu sách một lần để in danh sách và một lần trong `stock_summary` để cộng dồn số cuốn và tổng giá trị. |
| 2 — Nhập sách | $O(n)$ | `find_book` duyệt tuyến tính tối đa $n$ đầu sách để kiểm tra mã trùng; thao tác cộng dồn tồn hoặc `append` đầu sách mới vào cuối list tốn $O(1)$ (khấu hao). |
| 3 — Bán sách | $O(n)$ | `find_book` duyệt tuyến tính tối đa $n$ đầu sách để tìm mã; kiểm tra số lượng và trừ tồn kho tốn $O(1)$. |
| 4 — Top 3 sách tồn nhiều nhất | $O(n \log n)$ | `sorted()` sắp xếp $n$ đầu sách bằng Timsort tốn $O(n \log n)$ trong trường hợp tổng quát, sau đó cắt `[:3]` và in $k = 3$ dòng tốn $O(1)$. |
