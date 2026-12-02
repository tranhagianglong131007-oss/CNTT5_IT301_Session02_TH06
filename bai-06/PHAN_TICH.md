# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) |sub_choice (str), k (str) |1: sổ kèm số dư từng dòng 2: k giao dịch gần nhất |k sai Menu phụ sai |
| 2 |loại THU/CHI (str), số tiền (str) |in ra số dư  |Không đủ tiền trong quỹ: số dư |
| 3 (2 báo cáo) |sub_choice (str) |1: tổng thu, tổng chi, số dư. 2: top 3 khoản chi lớn nhất |Chưa có khoản chi nào. Menu phụ sai |
| 4 | in ra bảng đo | | |
| Menu chính, menu phụ |choice (str), sub_choice (str) |menu chạy chức năng | Lựa chọn không hợp lệ|

## 2. Luồng chương trình
Khởi tạo: Gọi make_book() tạo bản sao 6 giao dịch mẫu (book), quỹ đầu ca OPENING = 2000000.

Vòng lặp menu chính (while True):

Hiển thị menu và đọc choice.

"1" (Xem sổ quỹ): Đọc sub_choice; chọn 1 in sổ kèm số dư trong một lượt duyệt; chọn 2 đọc k và in k giao dịch mới nhất trước; sai sub_choice in Lựa chọn không hợp lệ..
"2" (Ghi giao dịch): Đọc loại (THU/CHI) và số tiền; kiểm tra hợp lệ và số dư; đúng thì sinh mã kế tiếp, thêm vào book và in Đã ghi . Số dư: .; lỗi thì in Lỗi: thông báo. và giữ nguyên sổ.
"3" (Báo cáo): Đọc sub_choice; chọn 1 in tổng thu, tổng chi, số dư; chọn 2 in top 3 khoản chi lớn nhất (hoặc Chưa có khoản chi nào.); sai sub_choice in Lựa chọn không hợp lệ..
"4" (Đo hiệu năng): Gọi benchmark() đo thời gian tính số dư và getsizeof với n = 20000, 40000, 80000 rồi in bảng.
"5" (Thoát): In Chốt ca với số dư . Tạm biệt! và dừng vòng lặp.
Khác: In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng |n(n + 1) / 2 | O(n^2)| |
| Một lượt duyệt |n |O(n) | |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo:

n | tính số dư (ms) | getsizeof list sổ (byte)
20000 | 0.97 | 173016
40000 | 1.57 (x1.6) | 351064
80000 | 3.16 (x2.0) | 711960

Nhận xét:
Khi n tăng gấp đôi (20.000 -> 40.000 -> 80.000), thời gian tính số dư tăng khoảng 2 lần, khớp với độ phức tạp tuyến tính O(n); getsizeof của list sổ cũng tăng xấp xỉ 2 lần theo cơ chế mở rộng mảng con trỏ động của list trong Python.