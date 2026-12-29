# phân tích và thiết kế lọc sản phẩm theo giá nguyễn kim
## 1 input / output
| chức năng | dữ liệu nhập | kết quả khi hợp lệ | thông báo trong các bẫy |
| 1 xem danh mục | không cần nhập | in toàn bộ danh mục và dòng có n sản phẩm | danh mục rỗng thì in có 0 sản phẩm |
| 2 lọc theo giá | chọn 1 đến 4 và nhập giá từ 0 đến 200000000 | lọc đúng khoảng hoặc dưới mức hoặc từ mức trở lên rồi in có n sản phẩm | hai đầu bằng giá vẫn được tính nếu giá từ lớn hơn giá đến thì báo lỗi khoảng giá không hợp lệ khoảng trống in có 0 sản phẩm chọn ngoài 1 đến 4 báo lỗi lựa chọn lọc phải từ 1 đến 4 |
| 3 gợi ý ngân sách | nhập ngân sách từ 0 đến 200000000 | in dòng vừa túi tiền nhất và dòng rẻ nhất vượt ngân sách | ngân sách nhỏ hơn mọi giá thì dòng vừa túi tiền là không có lớn hơn mọi giá thì dòng vượt ngân sách là không có danh mục rỗng thì cả hai đều là không có |
| 4 thêm sản phẩm | nhập giá mã nk và 4 chữ số tên 1 đến 40 ký tự | chèn đúng vị trí theo giá và mã rồi in đã thêm mã ở vị trí i | thêm cùng giá vẫn xếp đúng theo mã dữ liệu sai giá sai mã trùng mã hoặc sai tên thì báo lỗi và không thêm vào danh mục |
| 5 thoát | chọn 5 | in danh mục có n sản phẩm tạm biệt rồi dừng | nhập ngoài 1 đến 5 thì báo lựa chọn không hợp lệ và lặp lại menu |
## 2 luồng chương trình và menu phụ
chương trình khởi tạo danh mục mẫu gồm 8 sản phẩm và tập mã đang có rồi chạy vòng lặp menu chính
mỗi lượt hiển thị menu 1 đến 5 và đọc lựa chọn từ người dùng
nếu chọn 1 thì gọi hàm in toàn bộ danh mục
nếu chọn 2 thì vào menu phụ hiển thị 4 lựa chọn lọc đọc lựa chọn và giá tương ứng rồi gọi hàm lọc bằng bisect và cắt lát
nếu chọn 3 thì đọc ngân sách gọi hàm gợi ý và in kết quả hai dòng
nếu chọn 4 thì đọc giá mã tên gọi hàm thêm sản phẩm kiểm tra hợp lệ và chèn vào đúng vị trí
nếu chọn 5 thì in câu chào kết thúc và thoát vòng lặp
mọi lỗi dữ liệu đều được bắt bằng try except để in thông báo lỗi rồi quay lại menu chính mà không làm dừng chương trình
## 3 mốc tìm cho bisect và bảng vị trí trên dữ liệu mẫu
khi so sánh tuple trong python một bộ 1 phần tử chứa giá luôn nhỏ hơn bộ 3 phần tử có cùng giá vì phần đầu bằng nhau nhưng độ dài ngắn hơn nên bộ chứa giá đứng trước mọi sản phẩm cùng giá
nhờ tính chất đó `bisect_left` với mốc giá tìm được vị trí đầu tiên có giá lớn hơn hoặc bằng mốc đó
các mốc dùng cho từng truy vấn gồm:
- lọc trong khoảng dùng mốc `low` cho đầu trái và mốc `high + 1` cho đầu phải rồi cắt lát
- lọc dưới mức dùng mốc `price` rồi lấy phần từ đầu đến vị trí tìm được
- lọc từ mức trở lên dùng mốc `price` rồi lấy phần từ vị trí tìm được đến hết
- gợi ý theo ngân sách dùng mốc `budget + 1` để chia danh mục thành phần không vượt quá ngân sách ở bên trái và phần vượt ngân sách ở bên phải
bảng vị trí của các mốc trên danh mục mẫu 8 phần tử (chỉ số từ 0 đến 7):
| mốc tìm | vị trí trả về | phần tử ngay tại vị trí đó | ý nghĩa |
| 3990000 | 1 | nk1002 giá 3990000 | đứng ngay trước nhóm 3990000 |
| 4000000 | 3 | nk1001 giá 6490000 | đứng ngay sau nhóm 3990000 |
| 8990000 | 4 | nk1004 giá 8990000 | đứng ngay trước nhóm 8990000 |
| 9000000 | 6 | nk1003 giá 12990000 | đứng ngay sau nhóm 8990000 |
## 4 mốc giá đến + 1
vì giá là số nguyên nên điều kiện nhỏ hơn hoặc bằng `high` tương đương với nhỏ hơn `high + 1`
dùng `bisect_left` với mốc `high + 1` sẽ dừng tại phần tử đầu tiên có giá lớn hơn hẳn `high` giúp lấy trọn mọi sản phẩm có giá đúng bằng `high` ở bên trái
ngược lại nếu dùng `bisect_right` với bộ 1 phần tử chứa `high` thì vẫn cho kết quả sai vì mọi sản phẩm có giá bằng `high` đều là bộ 3 phần tử nên lớn hơn bộ 1 phần tử do đó `bisect_right` vẫn dừng ở trước nhóm `high` khiến toàn bộ sản phẩm đúng bằng giá đến bị bỏ sót
## 5 big o
- truy vấn lọc và gợi ý dùng `bisect_left` mất `o(log n)` để tìm vị trí kết hợp với cắt lát mất `o(k)` theo số kết quả trả về riêng hàm gợi ý chỉ truy cập trực tiếp hai phần tử kề nhau nên tổng thời gian là `o(log n)` chạy rất nhanh trên 100000 sản phẩm
- thêm sản phẩm dùng `bisect_left` mất `o(log n)` để tìm vị trí nhưng thao tác `insert` vào list phải dịch các phần tử phía sau nên độ phức tạp tổng là `o(n)` còn kiểm tra trùng mã trên tập `codes` chỉ mất `o(1)`
