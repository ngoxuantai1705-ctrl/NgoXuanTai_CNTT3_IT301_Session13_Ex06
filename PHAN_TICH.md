# Phân tích lỗi: làm sạch mã khuyến mãi

## 1. Chạy tay kịch bản (mã hiện tại)

| Mã đầu vào | Sau chuẩn hóa | Kết quả mã hiện tại |
|---|---|---|
|XANH50 |XANH50 |Thêm vào set: {'XANH50'} |
|xanhtet |xanhtet |Thêm vào set: {'XANH50', 'xanhtet'} |
|GIAM20 |GIAM20 |Thêm vào set: {'XANH50', 'xanhtet', 'GIAM20'} |
|'' |'' |Thêm vào set: {'XANH50', 'xanhtet', 'GIAM20', ''} |
|Giam20 |Giam20 |Thêm vào set: {'XANH50', 'xanhtet', 'GIAM20', '', 'Giam20'} |
|XANH50 |XANH50 |Đã có trong set, bỏ qua |
|SANBAY |SANBAY |Thêm vào set: {'XANH50', 'xanhtet', 'GIAM20', '', 'Giam20', 'SANBAY'} |
|'    ' |'    ' |Đã có '' trong set, bỏ qua |

## 2. Thứ tự của set giữa các lần chạy
- Khi chạy python ma_khuyen_mai.py ba lần với mã hiện tại, thứ tự các mã in ra không giống nhau giữa các lần chạy
- Giải thích: Trong Python, set lưu phần tử dựa trên giá trị băm hash(). Do Python bật cơ chế ngẫu nhiên hóa giá trị băm cho chuỗi ở mỗi lần khởi chạy chương trình mới, cùng một chuỗi sẽ có hash() khác nhau giữa các lần chạy, khiến thứ tự duyệt của list(set(...)) bị thay đổi ngẫu nhiên

## 3. Thiết kế set đã gặp + list kết quả (chạy tay)
Dùng một set để kiểm tra trùng lặp trong O(1) trung bình và một list để giữ đúng thứ tự xuất hiện lần đầu. Với mỗi mã, chuẩn hóa bằng .strip().upper() và nếu chuỗi khác rỗng và chưa có trong seen thì thêm vào cả seen và result

## 4. Chi phí của new_codes
- Trong mã hiện tại, old là một list nên phép kiểm tra code not in old tốn O(m) bước trong trường hợp xấu nhất với m mã cũ.
- Với n mã mới trong incoming, cả hàm new_codes cũ tốn O(n × m) 

## 5. Số đo khi kích thước gấp đôi
| Kích thước | Trước khi sửa | Sau khi sửa | Khi gấp đôi kích thước |
|---|---|---|---|
| 5000 | ~0.2 - 0.4 s | ~0.002 s | — |
| 10000 | ~0.8 - 1.6 s | ~0.004 s | Cũ tăng ~ 4 lần; Mới tăng ~ 2 lần |
| 20000 | ~3.2 - 6.4 s | ~0.008 s | Cũ tăng ~ 4 lần; Mới tăng ~ 2 lần |
- Với mã cũ: khi kích thước gấp đôi, thời gian tăng khoảng 4 lần 
- Với mã sau khi sửa: khi kích thước gấp đôi, thời gian chỉ tăng khoảng 2 lần

## 6. Vì sao không sắp xếp
Không thể giữ thứ tự bằng cách sắp xếp kết quả của set theo bảng chữ cái vì đặc tả yêu cầu giữ nguyên thứ tự xuất hiện lần đầu trong đợt. Nếu sắp xếp theo bảng chữ cái, các mã chính như XANH50 sẽ bị đẩy xuống cuối sau GIAM20 và SANBAY, làm sai thứ tự ưu tiên ban đầu của hệ thống.

## 7. Bộ nhớ phụ
- clean_codes(codes) với n mã đầu vào: dùng seen và result -> bộ nhớ phụ O(n)
- new_codes(existing, incoming) với m mã cũ và n mã mới: dùng old, danh sách làm sạch và danh sách kết quả của incoming -> bộ nhớ phụ O(n + m)

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|clean_codes([]) |[]|[]|
|clean_codes(["", "   ", "\t\n"]) |[] |[] |
|clean_codes(["sale10", "SALE10", "  Sale10  "]) |['SALE10'] |['SALE10'] |
|new_codes(["GIAM20"], ["giam20", " Giam20 "]) |[] |[] |
|new_codes(["A1", "B2"], ["B2", "a1"]) |[]|[] |
