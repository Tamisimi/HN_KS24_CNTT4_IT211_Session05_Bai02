### 1. REST yêu cầu dùng danh từ (số nhiều) cho đường dẫn (URL), không dùng động từ. Đúng hay sai?

**Trả lời:** Đúng.

**Ví dụ đúng:**
- GET /api/students
- POST /api/students/5

**Ví dụ sai:**
- GET /api/getAllStudents
- POST /api/createStudent

---

### 2. Các phương thức HTTP

| Method | Mục đích chính                  | Có body không? |
|--------|----------------------------------|----------------|
| GET    | Lấy thông tin tài nguyên         | Không          |
| POST   | Tạo mới tài nguyên               | Có             |
| PUT    | Cập nhật toàn bộ tài nguyên      | Có             |
| PATCH  | Cập nhật một phần tài nguyên     | Có             |
| DELETE | Xóa tài nguyên                   | Không          |

---

### 3. Phân biệt PUT và PATCH

Giả sử có sản phẩm:  
`{ "id": 1, "name": "Bút bi", "price": 5000 }`

- **PUT /products/1** với body `{ "name": "Bút mực" }`  
  → Kết quả: `{ "id": 1, "name": "Bút mực", "price": null }`  
  (Toàn bộ tài nguyên bị thay thế, các trường không gửi sẽ bị mất)

- **PATCH /products/1** với body `{ "name": "Bút mực" }`  
  → Kết quả: `{ "id": 1, "name": "Bút mực", "price": 5000 }`  
  (Chỉ thay đổi trường name, các trường khác giữ nguyên)

**Kết luận:** PUT là thay thế toàn bộ, PATCH là cập nhật một phần.

---

### 4. Mã trạng thái HTTP

| Mã  | Ý nghĩa                        | Tình huống ví dụ                     |
|-----|--------------------------------|--------------------------------------|
| 200 | OK                             | GET, PUT, PATCH thành công           |
| 201 | Created                        | POST tạo mới thành công              |
| 204 | No Content                     | DELETE thành công                    |
| 400 | Bad Request                    | Dữ liệu gửi lên không hợp lệ         |
| 404 | Not Found                      | Không tìm thấy tài nguyên            |
| 500 | Internal Server Error          | Lỗi phía máy chủ                     |