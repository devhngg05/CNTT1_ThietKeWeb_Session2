# [Tên Lớp]_IT103_Session02_Ex09 — Dựng lưới và phân cấp cho màn hình chọn loại xe

- **Mã bài:** `6aebda5e6f2da94ee286beec` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex09`

---

## Khu vực `Report`

### Bước 1: Tính số đo lưới 4 cột và chiều cao danh sách

1. **Vùng nội dung:** `375 - (16 × 2) = 343px`.
2. **Bề rộng 1 cột:** `(343 - 3 × 16) ÷ 4 = 295 ÷ 4 = 73,75px`.
3. **Bề rộng ô tên xe (2 cột):** `(73,75 × 2) + 16 = 163,5px`.
4. **Bề rộng nút `Đặt xe` (4 cột):** `343px` *(cao `48px`)*.
5. **Tổng chiều cao 3 hàng xe:** `(3 × 56) + (2 × 8) = 168 + 16 = 184px`.

### Bước 3: Kiểm tra 4 nguyên lý phân cấp thị giác & Trật tự F-Pattern (5 dòng)
1. **Kích thước:** Tên loại xe (`16px SemiBold`) và giá cước (`16px Bold`) lớn hơn hẳn thời gian chờ (`12px Regular`), còn nút `Đặt xe` rộng trọn 4 cột (`343 × 48px`).
2. **Độ tương phản:** Chỉ duy nhất nút `Đặt xe` mang màu nhấn `#10B981` chữ `#0F172A` (`7,04:1`), còn hàng `Car 4 chỗ` đang chọn nổi bật bằng viền đậm `2px #0F172A`, nền `#F1F5F9` và nhãn `✓ Đã chọn`.
3. **Khoảng trắng:** Mỗi hàng cách nhau `8px`, các cột cách nhau rãnh `16px`, và danh sách tách biệt rõ với nút `Đặt xe` ở đáy màn hình.
4. **Vị trí:** Tên xe neo dọc Cột 1–2, thời gian chờ ở Cột 3, toàn bộ giá cước thẳng hàng ở Cột 4 bên phải, và nút hành động chính khóa ở đáy.
5. **Trật tự quét F-Pattern:** `(1)` Đọc ngang hàng đầu `Bike` → `(2)` Trượt dọc mép trái qua `Car 4 chỗ`, `Car 7 chỗ` → `(3)` Quét dọc cột giá bên phải để so sánh → `(4)` Chốt bấm nút `Đặt xe` ở đáy.

### Bước 4: Thử với ứng dụng của bạn (Chọn hình thức giao hàng ShopeeFood)
- Dựng 3 hàng (`Giao Tiết kiệm`, `✓ Giao Nhanh (Đã chọn)`, `Giao Hỏa tốc`), mỗi hàng cao `56px`, cách nhau `8px` → **Tổng chiều cao = `184px`**.
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Căn cố định cột thời gian dự kiến ở Cột 3 và phí giao hàng ở Cột 4 trên danh sách gói vận chuyển ShopeeFood.
  2. *Mình đã áp dụng ở đâu:* Kết hợp viền `2px` đậm và nhãn `✓ Đã chọn` cho phương thức vận chuyển mặc định để người khiếm sắc vẫn nhận diện ngay.
