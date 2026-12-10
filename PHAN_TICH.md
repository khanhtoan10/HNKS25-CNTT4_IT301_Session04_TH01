# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

**Chức năng 1 - Xem lịch sử và điểm**

- Nhập: không nhập gì
- Ra: in từng hóa đơn có số thứ tự, rồi `Điểm: <p> - Hạng: <hạng>`
- Bẫy: lịch sử rỗng thì in `Chưa có hóa đơn nào.`; hóa đơn dưới 10.000đ được 0 điểm, đúng 10.000đ được 1 điểm

**Chức năng 2 - Thêm hóa đơn**

- Nhập: số tiền
- Ra: `Đã thêm hóa đơn <tiền>. Điểm mới: <p>`
- Bẫy: tiền ngoài 1.000 đến 5.000.000 hoặc không phải số nguyên (`500`, `12.5`, `abc`, bỏ trống) thì in `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`, lịch sử không đổi

**Chức năng 3 - Đếm hóa đơn lớn**

- Nhập: ngưỡng
- Ra: `Có <k> hóa đơn từ <ngưỡng> trở lên.` (bằng ngưỡng cũng tính)
- Bẫy: lịch sử rỗng thì ra 0; ngưỡng không phải số nguyên dương thì in `Lỗi: Ngưỡng phải là số nguyên dương`

**Chức năng 4 - Hóa đơn lớn nhất**

- Nhập: không nhập gì
- Ra: `Hóa đơn lớn nhất: <tiền>`
- Bẫy: lịch sử rỗng thì hàm trả `None`, chương trình in `Chưa có hóa đơn nào`

**Menu**

- Nhập: lựa chọn 1 đến 5. Chọn 5 thì in `Cảm ơn quý khách. Hẹn gặp lại!` rồi dừng
- Bẫy: `abc`, `7`, `2.5`, bấm Enter thì in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại, không dừng

## 2. Luồng chương trình

1. Tạo lịch sử bằng `make_bills()`
2. Lặp mãi: in menu, đọc lựa chọn
3. Chọn 1: in lịch sử, tính điểm bằng `total_points`, in hạng bằng `tiền`
4. Chọn 2: hỏi tiền, gọi `add_bill`. Nếu lỗi thì in `Lỗi: ...`, nếu được thì in số điểm mới
5. Chọn 3: hỏi ngưỡng, kiểm tra hợp lệ rồi gọi `count_big`
6. Chọn 4: gọi `largest`, nếu `None` thì in `Chưa có hóa đơn nào`
7. Chọn 5 thì dừng, chọn sai thì báo lỗi rồi lặp lại

## 3. Ba hàm đệ quy

**total_points**

- Cơ sở: list rỗng thì trả 0
- Bước đệ quy: điểm hóa đơn đầu (`bills[0] // 10000`) cộng `total_points(bills[1:])`
- Vì sao dừng: mỗi lần bỏ đi 1 hóa đơn nên cuối cùng list rỗng

**count_big**

- Cơ sở: list rỗng thì trả 0
- Bước đệ quy: nếu hóa đơn đầu `>= threshold` thì `1 + count_big(bills[1:], threshold)`, không thì chỉ `count_big(bills[1:], threshold)`
- Vì sao dừng: mỗi lần bỏ đi 1 hóa đơn nên cuối cùng list rỗng

**largest**

- Cơ sở: list rỗng trả `None`, list một hóa đơn trả chính nó
- Bước đệ quy: tìm số lớn nhất của `bills[1:]`, rồi so với hóa đơn đầu và lấy số lớn hơn
- Vì sao dừng: mỗi lần bỏ đi 1 hóa đơn nên cuối cùng còn một hóa đơn hoặc rỗng

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:

```
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0
= 21
```

## 4. Hội viên có 5.000 hóa đơn

Các hàm sẽ báo `RecursionError`. Mỗi hóa đơn là một lần gọi hàm chưa kết thúc, 5.000 hóa đơn thì có khoảng 5.000 lần gọi chồng lên nhau, mà Python mặc định chỉ cho khoảng 1.000 lần. Vì vậy với list quá dài thì nên dùng vòng lặp
