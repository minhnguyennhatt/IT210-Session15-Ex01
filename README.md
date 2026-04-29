Phần 1 - Phân tích logic
Cách đặt tên hàm findByCategoryAndPriceLessThan của bạn Junior Developer hiện tại có 2 sai sót nghiêm trọng so với quy tắc nghiệp vụ:

Sai điều kiện về Giá (Bỏ sót sản phẩm): Hậu tố PriceLessThan trong Spring Data JPA được dịch ra câu SQL với toán tử nhỏ hơn (<). Trong khi đó, nghiệp vụ yêu cầu "nhỏ hơn hoặc bằng" (<=). Điều này dẫn đến việc các sản phẩm có giá bằng chính xác với mức giá khách hàng nhập (maxPrice) bị loại khỏi kết quả.

Thiếu điều kiện về Tồn kho (Hiển thị sản phẩm hết hàng): Tên hàm hiện tại chỉ lọc theo Category và Price, hoàn toàn không có điều kiện kiểm tra số lượng tồn kho. Do đó, hệ thống sẽ kéo lên cả những sản phẩm có stockQuantity = 0, gây ra trải nghiệm tồi tệ cho người dùng khi bấm vào.

Ví dụ dữ liệu (Test Case) chứng minh lỗi:

Giả sử khách hàng tìm kiếm với thông số:

category = "Điện thoại"

maxPrice = 10.000.000 VNĐ

Trong cơ sở dữ liệu có 2 sản phẩm sau:

Sản phẩm A: Tên: "Samsung Galaxy A", Danh mục: "Điện thoại", Giá: 10.000.000 VNĐ, Tồn kho (stockQuantity): 5.

Sản phẩm B: Tên: "Oppo Reno", Danh mục: "Điện thoại", Giá: 8.000.000 VNĐ, Tồn kho (stockQuantity): 0.

Kết quả khi chạy qua code cũ (findByCategoryAndPriceLessThan):

Sản phẩm A bị loại (Bị sai): Vì giá 10.000.000 không < 10.000.000.

Sản phẩm B được trả về (Bị sai): Vì giá 8.000.000 < 10.000.000 và hệ thống không quan tâm đến việc tồn kho bằng 0.