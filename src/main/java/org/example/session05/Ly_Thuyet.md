
### Thiết kế RESTful API cho quản lý Sách và Thẻ mượn

| STT | Chức năng                                      | Method | URL                              | Query params (nếu có)              | Status thành công | Status lỗi       |
|-----|------------------------------------------------|--------|----------------------------------|------------------------------------|-------------------|------------------|
| 1   | Lấy danh sách sách (phân trang + lọc)         | GET    | `/books`                         | `?page=0&size=10&author=...`       | 200 OK            | 400 Bad Request  |
| 2   | Lấy thông tin chi tiết một sách                | GET    | `/books/{id}`                    | -                                  | 200 OK            | 404 Not Found    |
| 3   | Thêm sách mới                                  | POST   | `/books`                         | -                                  | 201 Created       | 400 Bad Request  |
| 4   | Cập nhật thông tin sách                        | PUT    | `/books/{id}`                    | -                                  | 200 OK            | 404 Not Found    |
| 5   | Cập nhật số lượng sách (chỉ 1 trường)         | PATCH  | `/books/{id}`                    | -                                  | 200 OK            | 404 Not Found    |
| 6   | Xóa sách                                       | DELETE | `/books/{id}`                    | -                                  | 204 No Content    | 404 Not Found    |
| 7   | Lấy danh sách thẻ mượn của một sách           | GET    | `/books/{bookId}/loans`          | -                                  | 200 OK            | 404 Not Found    |
| 8   | Tạo thẻ mượn mới (mượn sách)                  | POST   | `/loans`                         | -                                  | 201 Created       | 400 Bad Request  |
| 9   | Trả sách (cập nhật ngày trả)                  | PATCH  | `/loans/{id}/return`             | -                                  | 200 OK            | 404 Not Found    |
| 10  | Lấy danh sách tất cả thẻ mượn                  | GET    | `/loans`                         | `?borrowerName=...`                | 200 OK            | 400 Bad Request  |

**Ghi chú:**
- Sử dụng danh từ số nhiều cho resource (`books`, `loans`).
- Hỗ trợ phân trang và lọc theo tác giả cho endpoint lấy danh sách sách.
- Sử dụng sub-resource (`/books/{bookId}/loans`) để lấy thẻ mượn theo sách.