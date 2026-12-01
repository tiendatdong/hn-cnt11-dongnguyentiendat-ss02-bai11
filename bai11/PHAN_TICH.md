# Phân tích và thiết kế: giảm giá hàng loạt

# 1. Input / Output

Hàm Đầu vào (kiểu dữ liệu) Trả về khi hợp lệ Trả về / báo lỗi trong các bẫy
discounted_price(price, percent) price: số nguyên; percent: số nguyên Giá sau giảm, làm tròn xuống nghìn đồng, tối thiểu 1.000đ Báo ValueError nếu percent nhỏ hơn 1 hoặc lớn hơn 90
apply_discount_in_place(prices, percent) prices: list số nguyên; percent: số nguyên None, đồng thời thay đổi trực tiếp list ban đầu Báo ValueError nếu percent không hợp lệ; list không bị thay đổi
discounted_copy(prices, percent) prices: list số nguyên; percent: số nguyên Một list mới chứa giá đã giảm Báo ValueError nếu percent không hợp lệ; list gốc không thay đổi
total_after_discount(prices, percent) prices: list số nguyên; percent: số nguyên Tổng giá sau giảm Báo ValueError nếu percent không hợp lệ; không tạo list mới

# 2. Công thức làm tròn xuống đến nghìn đồng

Công thức:
discounted = price _ (100 - percent) // 100discounted = (discounted // 1000) _ 1000discounted = max(discounted, 1000)

Giá gốc Giảm 15% trước làm tròn Sau làm tròn
259.000 220.150 220.000
99.000 84.150 84.000
1.500 1.275 1.000

# 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử ban đầu:
prices = [259000, 99000, 1490000, 1500]

Sau discounted_price(259000, 15):
prices ──> [259000, 99000, 1490000, 1500]
Kết quả: 220000

List gốc không thay đổi.

Sau apply_discount_in_place(prices, 15):
prices ──> [220000, 84000, 1266000, 1000]

Thay đổi trực tiếp các phần tử trong list ban đầu.

Sau discounted_copy(prices, 15):
prices ───────> [259000, 99000, 1490000, 1500]

result ───────> [220000, 84000, 1266000, 1000]

Tạo list mới, list gốc vẫn giữ nguyên.

Sau total_after_discount(prices, 15):
prices ──> [259000, 99000, 1490000, 1500]

Tổng: 1571000

Chỉ tính tổng, không thay đổi list.

# 4. Độ phức tạp

Gọi n là số phần tử trong list.
Hàm Thời gian Bộ nhớ phụ
discounted_price O(1) O(1)
apply_discount_in_place O(n) O(1)
discounted_copy O(n) O(n)
total_after_discount O(n) O(1)

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè?

- discounted_copy tạo thêm một list mới, tốn O(n) bộ nhớ.
- apply_discount_in_place sửa trực tiếp list ban đầu, chỉ tốn O(1) bộ nhớ phụ.
- Vì vậy, áp dụng giảm giá trực tiếp sẽ tiết kiệm bộ nhớ hơn.

# 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không?

- discounted_price: kiểm tra percent 1 lần mỗi lần gọi.
- apply_discount_in_place: kiểm tra percent trước khi sửa list, sau đó mỗi phần tử gọi discounted_price và kiểm tra thêm một lần.
- discounted_copy: mỗi phần tử gọi discounted_price nên kiểm tra percent theo từng phần tử.
- total_after_discount: kiểm tra percent trước vòng lặp, sau đó mỗi phần tử gọi discounted_price và kiểm tra thêm một lần.
