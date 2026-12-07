# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lộ trình | Lựa chọn menu "1" (str) | Danh sách điểm dừng dạng 1. Tên -> 2. Tên -> ... | Nếu danh sách rỗng in Lộ trình trống. |
| 2. Chèn điểm dừng | Vị trí pos (int), tên điểm name (str) | Đã chèn vào vị trí <pos> (dịch <k> điểm). | - Không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>- Ngoài khoảng [1, n+1]: Lỗi: Vị trí phải từ 1 đến <n+1><br>- Tên rỗng hoặc > 40 ký tự: Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự |
| 3. Xóa điểm dừng | Vị trí pos (int) | Đã xóa <tên> (dịch <k> điểm). | - Không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>- Ngoài khoảng [1, n] hoặc rỗng: Lỗi: Vị trí phải từ 1 đến <n> |
| 4. Sắp lại lộ trình | Lựa chọn phụ ("1" hoặc "2"), vị trí k (int) nếu chọn "2" | - Chọn 1: Đã đảo ngược (<swaps> lần đổi chỗ).<br>- Chọn 2: Đã xoay (<swaps> lần đổi chỗ). | - Chọn menu phụ sai: Lựa chọn không hợp lệ.<br>- k không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>- k ngoài [1, n]: Lỗi: Vị trí phải từ 1 đến <n> |
| 5. Thoát / Menu sai | Lựa chọn menu (str) | Chúc tài xế giao hàng thuận lợi! và kết thúc | Nhập khác 1..5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo lộ trình mẫu gồm 5 điểm dừng bằng make_route().
2. Bắt đầu vòng lặp vô hạn while True:
   - Hiển thị menu chính gồm 5 chức năng.
   - Đọc chuỗi lựa chọn của người dùng và dùng cấu trúc rẽ nhánh match-case để điều hướng:
     - Case "1": Duyệt qua danh sách kèm chỉ số từ 1 và nối bằng ký tự -> để in ra màn hình.
     - Case "2": Gọi read_pos() đọc vị trí, đọc chuỗi tên điểm dừng, gọi insert_stop(). Nếu phát sinh ValueError ở bất kỳ bước nào, khối try-except bắt lỗi và in Lỗi: <thông báo> rồi quay lại vòng lặp chính.
     - Case "3": Gọi read_pos() đọc vị trí, gọi remove_stop(). Nếu lỗi (lộ trình rỗng, vị trí sai định dạng hoặc ngoài khoảng), bắt ValueError và in thông báo lỗi.
     - Case "4": Hiển thị menu phụ 2 lựa chọn. Nếu chọn "1", gọi reverse_route(). Nếu chọn "2", đọc k và gọi rotate_route() trong khối try-except. Nhập khác "1" hoặc "2" thì báo Lựa chọn không hợp lệ..
     - Case "5": In câu chào tạm biệt và dùng break để thoát vòng lặp, kết thúc chương trình.
     - Case mặc định (_): Báo lựa chọn không hợp lệ và tiếp tục vòng lặp.

## 3. Số điểm phải dịch

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n | n - i + 1 | 0 (tại n + 1) | O(n) |
| Xóa | n - 1 | n - i | 0 (tại n) | O(n) |

Giải thích chi tiết (với lộ trình có n điểm dừng và thao tác tại vị trí thứ i):
- Khi chèn, chương trình mở rộng list thêm 1 ô ở cuối rồi dịch ngược từ chỉ số n về i - 1 để tránh ghi đè dữ liệu. Chèn ở cuối (i = n + 1) không dịch phần tử nào; chèn ở đầu (i = 1) phải dịch toàn bộ n phần tử sang phải.
- Khi xóa, chương trình dịch xuôi từ chỉ số i - 1 lên n - 2 rồi dùng pop() ở cuối. Xóa ở cuối (i = n) không dịch phần tử nào; xóa ở đầu (i = 1) phải dịch n - 1 phần tử sang trái.

## 4. Xoay bằng ba lần đảo

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu | ["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"] |
| Đảo đoạn sau | ["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"] |
| Đảo cả list | ["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"] |

Số lần đổi chỗ, bộ nhớ phụ:
- Minh họa trên 5 điểm mẫu ["Kho Quận 1", "Chợ Bến Thành", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"] với k = 3: đảo đoạn đầu (chỉ số 0..1) mất 1 lần đổi chỗ, đảo đoạn sau (chỉ số 2..4) mất 1 lần đổi chỗ, đảo cả list (chỉ số 0..4) mất 2 lần đổi chỗ, tổng cộng 4 lần đổi chỗ.
- Về tổng quát, gọi đoạn đầu gồm k - 1 phần tử là A và đoạn sau gồm n - k + 1 phần tử là B. Mảng ban đầu là AB, sau khi đảo từng đoạn được A^R B^R, và đảo toàn bộ mảng cho ra (A^R B^R)^R = BA.
- Số lần đổi chỗ: Tổng độ dài các đoạn cần đảo là (k - 1) + (n - k + 1) + n = 2n. Mỗi lần đổi chỗ hoán vị 2 phần tử nên tổng số lần đổi chỗ không vượt quá n lần (độ phức tạp thời gian O(n)). Với n = 200.000, thuật toán thực hiện tối đa 200.000 lần đổi chỗ.
- Bộ nhớ phụ: Thuật toán hoán đổi trực tiếp tại chỗ bằng hai biến chỉ số left và right nên tốn O(1) bộ nhớ phụ, không cấp phát thêm danh sách trung gian như cách dùng cắt lát O(n).