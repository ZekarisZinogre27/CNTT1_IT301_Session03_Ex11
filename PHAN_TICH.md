# Phân tích và thiết kế: đọc số tiền người dùng nhập

## 1. Input / Output
 
| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `digits_value` | Chuỗi str | Số nguyên int, ví dụ 2024 ra 2024, 007 ra 7 | None khi chuỗi rỗng hoặc có ký tự không phải chữ số, ví dụ 12a3 và -5 |
| `parse_amount` | Chuỗi str do người dùng nhập | Số nguyên int, ví dụ 1.234.567đ ra 1234567, 0 ra 0 | None khi sai nhóm dấu chấm như 1.23.456, .500, 1.000., 1234.567, 1..000; khi có ký tự lạ như 12a, -5.000, 5,000; khi rỗng, chỉ có khoảng trắng hoặc chỉ có đ |
| `total_amounts` | List các chuỗi | Cặp gồm tổng tiền hợp lệ và số dòng lỗi, ví dụ 1205500 và 1 | List rỗng ra 0 và 0; dòng sai chỉ được đếm vào số dòng lỗi, không làm hỏng tổng |
 
## 2. Ba câu hỏi kiểm tra
 
| Câu hỏi | digits_value | total_amounts |
|---|---|---|
| Cơ sở | Chuỗi rỗng ra None; chuỗi một ký tự ra giá trị của ký tự đó, hoặc None nếu không phải chữ số | List rỗng ra 0 và 0 |
| Phần ghép | Lấy giá trị của phần đã bỏ chữ số cuối, nhân 10 rồi cộng chữ số cuối; nếu phần đó là None thì trả None | Lấy kết quả của phần đã bỏ dòng đầu, rồi cộng dòng đầu vào: hợp lệ thì cộng tiền vào tổng, không hợp lệ thì tăng số dòng lỗi thêm 1 |
| Tiến về cơ sở | Bỏ chữ số cuối bằng digits[:-1], độ dài giảm 1 sau mỗi lần | Bỏ dòng đầu bằng texts[1:], số dòng giảm 1 sau mỗi lần |
 
## 3. Chạy tay digits_value("305"); None được truyền lên thế nào
 
- Từ 3 ra 3
- Từ 30 ra 3 nhân 10 cộng 0, bằng 30
- Từ 305 ra 30 nhân 10 cộng 5, bằng 305
 
Kết quả là 305.
 
Cách None đi lên: lấy chuỗi 3a0. Lời gọi ngoài cùng cần kết quả của 3a. Lời gọi này thấy chữ số cuối là a, không phải chữ số, nên trả None. Lời gọi ngoài nhận được None thì trả None lên tiếp. Nó không được tính None nhân 10, vì sẽ báo lỗi TypeError. Vì vậy chỉ cần một ký tự sai ở vị trí nào thì cả chuỗi ra None.
 
## 4. Các bước của parse_amount
 
1. Bỏ khoảng trắng hai đầu chuỗi.
2. Nếu chuỗi kết thúc bằng chữ đ thì bỏ chữ đó, rồi bỏ khoảng trắng hai đầu lần nữa.
3. Tách chuỗi theo dấu chấm thành các nhóm.
4. Nếu có từ hai nhóm trở lên thì nhóm đầu phải dài từ 1 đến 3 ký tự, các nhóm sau phải dài đúng 3 ký tự. Sai thì trả None.
5. Nối các nhóm lại thành một chuỗi rồi đưa cho digits_value. Hàm này tự trả None khi chuỗi rỗng hoặc có ký tự lạ.
 
Chuỗi không có dấu chấm chỉ có một nhóm nên không bị kiểm tra độ dài nhóm.
 
## 5. Bỏ chữ số cuối và bỏ chữ số đầu
 
Bỏ chữ số cuối đơn giản hơn. Chữ số cuối luôn ở hàng đơn vị, nên chỉ cần lấy giá trị phần còn lại nhân 10 rồi cộng chữ số cuối. Không cần biết chuỗi dài bao nhiêu.
 
Bỏ chữ số đầu khó hơn. Chữ số đầu thuộc hàng nào còn phụ thuộc độ dài phần còn lại, nên phải tính thêm lũy thừa của 10. Phần còn lại cũng có thể bắt đầu bằng số 0 như 05, dễ gây nhầm.
 
Vì vậy code chọn cách bỏ chữ số cuối.
 
## 6. Độ phức tạp
 
Code cắt chuỗi và cắt list nên mỗi lần gọi phải sao chép phần còn lại.
 
- `digits_value`: có d lời gọi, mỗi lần cắt chuỗi tốn thời gian tỉ lệ với d, nên tổng là O(d²), với d là số chữ số.
- `parse_amount`: phần nặng nhất là digits_value nên cũng là O(d²).
- `total_amounts`: có n lời gọi, mỗi lần cắt list tốn thời gian tỉ lệ với n, nên phần cắt tốn O(n²). Mỗi dòng còn phải gọi parse_amount tốn O(d²), nên tổng là O(n² + n × d²), với n là số dòng.
- Độ sâu đệ quy là n. List dài hơn khoảng 1000 dòng sẽ gặp RecursionError.
- Nếu truyền chỉ số thay cho việc cắt thì digits_value còn O(d) và total_amounts còn O(n × d).