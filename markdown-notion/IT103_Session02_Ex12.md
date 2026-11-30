# [Tên Lớp]_IT103_Session02_Ex12 — So sánh vị trí tổng tiền và nút chính trên màn hình xác nhận chuyến

- **Mã bài:** `6aebdaae6f2da94ee286f4d8` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex12`
- **Cước chuyến 15 km giờ cao điểm:** `(12.000 + 13 × 4.500) × 1,2 = 70.500 × 1,2 = 84.600đ`

---

## Khu vực `Report`

### Bước 1: Trả lời 3 câu hỏi

1. **Câu 1 (Sticky Bottom Bar & Thumb Zone):** Trên điện thoại cầm một tay, nửa dưới màn hình nằm gọn trong vùng vươn tự nhiên của ngón cái (*Natural Thumb Zone*), giúp bấm nhanh mà không cần rướn ngón tay hay đổi thế cầm; đồng thời thanh đáy cố định giúp hành động chính luôn xuất hiện ở vị trí dự đoán được thay vì trôi nổi ở giữa màn hình như Cách C.
2. **Câu 2 (Tính kích thước & tọa độ `x` ở Cách A):**
   - Bề rộng ô tổng tiền (2 cột: Cột 1 và Cột 2): `(73,75 × 2) + 16 =` **`163,5px`**.
   - Tọa độ `x` bắt đầu của nút `Xác nhận đặt xe` (đầu Cột 3): `16 (lề trái) + 163,5 (ô tổng tiền 2 cột) + 16 (rãnh giữa Cột 2 & 3) =` **`195,5px`**.
3. **Câu 3 (Điểm neo Z-Pattern):** Theo trật tự Z-Pattern `(1) trên-trái → (2) trên-phải → (3) dưới-trái → (4) dưới-phải`, tổng tiền ở góc dưới-trái của Cách A là **điểm neo thứ 3**.

### Bước 2: Chọn cách nào, vì sao (Đúng 3 câu)

Tôi chọn **Cách A** (đặt tổng tiền `84.600đ` ở dưới-trái Cột 1–2 và nút `Xác nhận đặt xe` ở dưới-phải Cột 3–4). Cách này gom thông tin quan trọng nhất và nút bấm chốt đơn vào hai điểm cuối liên tiếp của luồng quét Z-Pattern ngay trong vùng ngón cái, tránh bắt mắt nhảy xa từ đỉnh xuống đáy như Cách B. Bằng chứng ở Bước 1 là tổng tiền giữ **điểm neo thứ 3** (rộng `163,5px`) nằm sát cạnh trái nút chính bắt đầu tại **`x = 195,5px`**, giúp Mai đối chiếu giá tức thì trước khi bấm.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Chốt đặt phòng khách sạn)
- **4 góc Z-Pattern:** `(1)` Trên-trái: Tên phòng Deluxe & số đêm → `(2)` Trên-phải: Huy hiệu `Giảm 15%` → `(3)` Dưới-trái: Tổng tiền `1.680.000đ` → `(4)` Dưới-phải: Nút `Đặt phòng` (`48px`).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Đưa tổng giá phòng xuống thanh Sticky Bottom Bar (Cột 1–2) sát cạnh nút `Đặt phòng` (Cột 3–4) để khách thấy giá cuối cùng ngay lúc bấm.
  2. *Mình đã áp dụng ở đâu:* Đặt nút hành động chính ở nửa phải thanh đáy (`x = 195,5px`) thuận chiều ngón cái tay phải.
