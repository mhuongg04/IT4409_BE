1. Backend: 
- Sử dụng hàm Number.isInteger(age) để kiểm tra age có phải số nguyên hay không, nếu không phải, trả về mã 400
- Promise.all cho cả users và total: chạy đồng thời cả 2 truy vấn bằng thời gian với truy vấn chậm nhất

2. Frontend
- STT tăng theo trang: truyền thêm props page, limit
Khi sang trang mới, biến firstindex = limit * (page-1) là STT đầu tiên tính từ trang đó, cộng vào index trong hàm map ở table để tăng index lên bằng đúng với trang tuowng ứng
- Chuẩn hóa dữ liệu: nếu giữa 2 từ có nhiều hơn 1 khoảng trắng thì thay bằng khoảng trắng duy nhất, và loại bỏ khoảng trắng đầu, cuối chuỗi