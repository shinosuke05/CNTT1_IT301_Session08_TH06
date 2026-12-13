# Phân tích và thiết kế: lệnh chờ Agribank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | choice (str, "1".."5") | Chạy chức năng tương ứng; chọn "5" in Agribank cảm ơn quý khách! và thoát | Nhập sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| 1. Xem lệnh chờ | Không cần nhập thêm | In từng dòng <mã> \| <stk> \| <tiền> và Tổng: <n> lệnh, <tổng tiền> | Danh sách rỗng vẫn in Tổng: 0 lệnh, 0đ |
| 2. Nhập lệnh | account_text (str), amount_text (str) | Đã nhập <mã>: <tiền>. Còn <size> lệnh chờ. | STK không đủ 13 chữ số: Lỗi: Số tài khoản phải gồm 13 chữ số<br>Số tiền ngoài 10.000..500.000.000, âm, thập phân, chữ: Lỗi: Số tiền phải là số nguyên từ 10.000 đến 500.000.000 |
| 3. Xử lý lệnh | k_text (str số nguyên dương) | In từng dòng Đã xử lý <mã>: <tiền> rồi Còn <size> lệnh chờ. (k > size xử lý hết) | k không phải số nguyên dương (0, âm, chữ, rỗng): Lỗi: Số lệnh phải là số nguyên dương<br>Hết lệnh chờ: Lỗi: Không có lệnh chờ xử lý |
| 4. Đo so sánh với list | Không cần nhập thêm | Bảng n \| pop(0) (ms) \| remove_first (ms) với 10000, 20000, 40000 và dòng Bộ nhớ mỗi phần tử: list <x> byte, node <y> byte | Dựng dữ liệu nằm ngoài phần đo thời gian; đo đúng sys.getsizeof trên máy chạy |

## 2. Luồng chương trình
1. Khởi tạo hàng đợi mẫu line = make_line() (LC0001 đến LC0004, size = 4, issued = 4).
2. Vào vòng lặp while True: gọi show_menu(), nhận choice = input("Chọn chức năng (1-5): ").strip().
3. Nếu choice == "1": duyệt từ line.head in từng lệnh, sau đó in Tổng: <line.size> lệnh, <money(pending_total(line))>.
4. Nếu choice == "2": nhận tài khoản và số tiền, gọi submit(line, account_text, amount_text). Thành công in Đã nhập ...; gặp ValueError in Lỗi: <err>.
5. Nếu choice == "3": nhận k_text, gọi process(line, k_text). Thành công in từng lệnh đã xử lý và số lệnh còn lại; gặp ValueError in Lỗi: <err>.
6. Nếu choice == "4": gọi bench_drain(SIZES) và memory_per_item(), in bảng thời gian và số byte mỗi phần tử.
7. Nếu choice == "5": in Agribank cảm ơn quý khách! và break.
8. Các lựa chọn khác: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5..

## 3. Thời gian

| Thao tác | list | Danh sách liên kết | Lý do |
|---|---|---|---|
| Lấy một phần tử ở đầu | pop(0): $O(n)$ | remove_first(): $O(1)$ | list.pop(0) dời toàn bộ $n - 1$ phần tử còn lại sang trái 1 ô; remove_first() chỉ cập nhật head (và tail = None khi size == 0) không duyệt danh sách. |
| Lấy hết $n$ phần tử | $\sum_{i=1}^{n} (n - i) = O(n^2)$ | $n \times O(1) = O(n)$ | Lấy liên tiếp $n$ lần từ đầu khiến pop(0) tăng bậc hai theo $n$, còn remove_first() tăng tuyến tính theo $n$. |

Phiên bản Python, máy đo: (chạy chức năng 4 trên máy bạn để ghi nhận số liệu thực tế; khi $n$ gấp đôi, pop(0) tăng khoảng ~4 lần theo $O(n^2)$, còn remove_first tăng khoảng ~2 lần theo $O(n)$)

| n | pop(0) (ms) | remove_first (ms) |
|---|---|---|
| 10.000 | (số đo máy bạn) | (số đo máy bạn) |
| 20.000 | (số đo máy bạn) | (số đo máy bạn) |
| 40.000 | (số đo máy bạn) | (số đo máy bạn) |

## 4. Bộ nhớ
 Mỗi ô list: (sys.getsizeof([0]  1000) - sys.getsizeof([])) / 1000 = 8 byte (1 con trỏ tham chiếu 64-bit trên Python 64-bit).
 Mỗi Node: sys.getsizeof(Node(0)) + sys.getsizeof(Node(0).__dict__) = 152 byte (trên CPython 64-bit mặc định không dùng __slots__).
 Vì sao Node tốn hơn: Mỗi Node là một đối tượng Python riêng biệt có header đối tượng, con trỏ kiểu (PyTypeObject), hai thuộc tính value và next, kèm từ điển thuộc tính riêng (__dict__ chứa bảng băm lưu tên khóa "value", "next" và con trỏ giá trị), trong khi một ô trong list chỉ lưu 1 con trỏ 8 byte.
 Chênh lệch với 40.000 lệnh: Mỗi node dư hơn mỗi ô list khoảng 152 - 8 = 144 byte. Với 40.000 lệnh, phần chênh lệch là 40.000  144 = 5.760.000 byte $\approx$ 5.625 KiB (5.760.000 / 1024).

## 5. Kết luận
Với ngày cao điểm hàng chục nghìn lệnh chuyển tiền liên ngân hàng tại Agribank, việc đổi từ list.pop(0) ($O(n^2)$ khi xả hết hàng đợi) sang danh sách liên kết đơn có head, tail, size (add_last và remove_first đều $O(1)$) giúp tốc độ xử lý nhanh và ổn định theo quy mô lệnh. Mức chênh lệch khoảng ~5,6 MiB cho 40.000 lệnh là hoàn toàn chấp nhận được so với lợi ích lớn về độ trễ và thông lượng xử lý hàng đợi.