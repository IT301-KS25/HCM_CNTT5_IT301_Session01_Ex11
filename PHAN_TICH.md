# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | price: int, percent: int|int (giá sau giảm) |Bẫy 1: ValueError("Phần trăm giảm phải từ 1 đến 90."). <br>Bẫy 2: làm tròn xuống. <br>Bẫy 3: (Giá sàn) kết quả giá = 0 thì nâng lên 1.000 |
| `apply_discount_in_place(prices, percent)` |prices: list[int], percent: int |None |Bẫy 1: ValueError và list giữ nguyên. <br>Bẫy 5: trả về None, không gán lại. [] chạy bình thường|
| `discounted_copy(prices, percent)` | prices: list[int], percent: int| list[int] mới, cùng thứ tự và độ dài| Bẫy 1: ValueError. <br>Bẫy 4: prices giữ nguyên. [] trả về []|
| `total_after_discount(prices, percent)` | prices: list[int], percent: int|int, tổng giá sau giảm | Bẫy 1: ValueError. [] trả về 0|

## 2. Công thức làm tròn xuống đến nghìn đồng

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 259000 x 85/100 = 220.150 |220.000 |
| 99.000 | 99000 x 85/100 = 84.150 |84.000 |
| 1.500 | 1500 x 85/100 = 1.275 | 1000|

## 3. Hình các list trong bộ nhớ sau mỗi hàm
apply_discount_in_place: 
<br>trước:  prices ─> [259000, 99000, 1490000, 1500]
<br>sau:    prices ─> [220000, 84000, 1266000, 1000]

<br><br>discounted_copy:
<br>prices ─> [259000, 99000, 1490000, 1500]
<br>result ─> [220000, 84000, 1266000, 1000]

<br><br>total_after_discount:
<br>prices ─> [259000, 99000, 1490000, 1500]   (không đổi)
<br>total  ─> 1571000                          (int)
## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` |O(1) | O(1)|
| `apply_discount_in_place` |O(n) | O(1)|
| `discounted_copy` |O(n) | O(n)|
| `total_after_discount` |O(n) |O(1) |

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè:
<br>--> Cách đó cần tạo list mới 200.000 phần tử, trong khi đề yêu cầu bộ nhớ phụ O(1). Trong lúc chạy có hai list cùng tồn tại (400.000 phần tử).
Viết prices = discounted_copy(prices, 15) chỉ cho tên prices trong hàm trỏ sang list mới. List của gian hàng ở bên ngoài không đổi, nên giá thật không được cập nhật.
## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không
Trong discounted_copy, discounted_price được gọi 1 lần cho mỗi sản phẩm nên phép kiểm tra percent chạy 200.000 lần.
<br>Mỗi lần kiểm tra là O(1) (so sánh hai số), nên tổng thời gian vẫn là O(n). Big-O không đổi, chỉ tăng hằng số.
<br>percent là cùng một giá trị cho mọi sản phẩm, nên nếu sai thì nó sai ngay ở lần gọi đầu tiên, trước khi có phép gán nào. List không bị giảm giá dở dang. Riêng gian hàng trống thì không có lần gọi nào, nên không báo lỗi (đúng yêu cầu "gian hàng trống chạy bình thường").