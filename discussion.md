# Câu 1: Tại sao em lại đặt phần dữ liệu "Tổng lợi nhuận toàn cầu" vào thẻ <tfoot> thay vì đặt nó ở dòng cuối cùng của <tbody>?
Em sử dụng thẻ <tfoot> vì "Tổng lợi nhuận toàn cầu" là dữ liệu tổng hợp được tính toán từ các dữ liệu chi tiết trong <tbody>, chứ không phải một bản ghi dữ liệu độc lập.

Về mặt ngữ nghĩa (Semantic HTML), mỗi thẻ có một nhiệm vụ riêng:
- <thead>: Chứa tiêu đề của các cột.
- <tbody>: Chứa dữ liệu chi tiết về lợi nhuận của từng khu vực và mảng kinh doanh.
- <tfoot>: Chứa dữ liệu tổng hợp của bảng.
Nếu đặt dòng tổng vào cuối <tbody>, bảng vẫn có thể hiển thị giống nhau về mặt giao diện, nhưng sẽ không thể hiện rõ sự khác biệt về mặt ngữ nghĩa giữa dữ liệu chi tiết và dữ liệu tổng hợp.

Việc sử dụng <tfoot> giúp mã nguồn có cấu trúc rõ ràng, dễ bảo trì và hỗ trợ các công nghệ trợ năng hiểu cấu trúc bảng tốt hơn.

# Câu 2: Khi em dùng rowspan="2" ở cột đầu tiên của dòng số 1, thì ở dòng số 2, số lượng thẻ <td> em phải viết sẽ thay đổi như thế nào so với bình thường?
Số lượng thẻ <td> ở dòng thứ hai sẽ giảm đi một thẻ, tức là từ 5 thẻ xuống còn 4 thẻ.
Do đó, ở hàng thứ hai, em không cần khai báo lại ô "Châu Á". Nếu vẫn viết đủ 5 thẻ <td>, dữ liệu sẽ bị lệch cột do vị trí cột đầu tiên đã được chiếm bởi ô từ hàng trước.
