# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu)         | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy  |
| --------- | --------------------------- | ------------------------ | ------------------------ |
| 1         | không nhập                  | in ra danh sách          | kho rỗng:danh sách trống |
| 2         | code (str);                 | đã có: đã cộng thêm      | trống: lỗi               |
|           | nếu đã có: qty_text (str);  | mới: đã thêm             | sách đã có trong kho:lỗi |
|           | nếu mới: title, price_text, |                          | không phải số nguyên     |
|           |                             |                          | dương: lỗi               |
|           | qty_text (str)              |                          |                          |
| 3         | code (str), qty_text (str)  | đã bán sách              | kho rỗng: lỗi            |
| 4         | không cần nhập              | tiêu đề top 3 sách tồn   |                          |
|           |                             | và tối đa 3              |                          |
| Menu      | nhập từ 1-5(str)            | chọn 1-5                 | ngoài 1-5: lỗi           |

## 2. Luồng chương trình

## Khởi tạo danh sách có 5 dữ liệu mẫu

## Menu có 5 chức năng

Yêu cầu nhân viên chọn 1-5:
Chức năng 1: show_books(books)
Chức năng 2: gọi receive_menu(books) (hỏi mã -> tìm sách -> cộng tồn bằng add_stock hoặc thêm mới bằng add_book; bắt ValueError để in lỗi mà không dừng chương trình)
Chức năng 3: gọi sell_menu(books) (hỏi mã và số lượng -> gọi sell_book; bắt ValueError để in lỗi mà không làm đổi kho)
Chức năng 4: gọi top_menu(books)
Chức năng 5:thoát

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không được sắp xếp thẳng trên danh sách kho books (ví dụ books.sort()) vì sẽ làm xáo trộn thứ tự các đầu sách gốc trong kho (ảnh hưởng đến số thứ tự khi xem kho ở chức năng 1 và thứ tự ưu tiên khi có nhiều sách cùng số tồn).
Cách làm: dùng sorted(books, key=lambda book: -book[2])[:k]. Hàm sorted() trả về danh sách mới nên không làm đổi thứ tự books, đồng thời thuật toán Timsort trong Python có tính ổn định nên các đầu sách tồn bằng nhau vẫn giữ đúng thứ tự trong kho.
Bộ nhớ phụ: tốn thêm O(n) theo n (số đầu sách), vì sorted() tạo ra một list mới chứa n tham chiếu tới các đầu sách trước khi cắt lấy k phần tử đầu.

## 4. Big-O

| Chức năng               | Big-O thời gian | Lý do |
| ----------------------- | --------------- | ----- |
| 1. Xem kho sách         | O(n)            |       |
|                         |                 |       |
| 2. Nhập sách            | O(n)            |       |
|                         |                 |       |
|                         |                 |       |
| 3. Bán sách             | O(n)            |       |
|                         |                 |       |
|                         |                 |       |
| 4. Top 3 tồn nhiều nhất | O(nlogn)        |       |
