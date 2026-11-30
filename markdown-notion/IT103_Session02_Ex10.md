# [Tên Lớp]_IT103_Session02_Ex10 — So sánh cách thể hiện phụ phí mưa trên thẻ cước phí

- **Mã bài:** `6aebda5e6f2da94ee286bfe0` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex10`

---

## Khu vực `Report`

### Bước 1: Trả lời 3 câu hỏi

1. **Câu 1 — Đo độ tương phản của 3 cách (chữ 12px thường, ngưỡng `≥ 4,50:1`):**
   - **Cách A** (`#FFFFFF` trên `#C2410C`): **`5,18:1`** → **Đạt**.
   - **Cách B** (`#FB923C` trên `#FFFFFF`): **`2,26:1`** → **Trượt**.
   - **Cách C** (`#10B981` trên `#FFFFFF`): **`2,54:1`** → **Trượt**.
2. **Câu 2 — Cách gây phân tâm thị giác nhất:**
   - **Cách C** khiến mắt bị phân tâm nhất giữa nút chính `"Xác nhận đặt xe"` và thông tin phụ phí, vì nó chiếm dụng màu điểm nhấn `#10B981` (vốn chỉ dành riêng cho vùng `10%` CTA) và đặt sát cạnh nút bấm chính, gây cạnh tranh thị giác trực tiếp.
3. **Câu 3 — Khoản phụ phí mưa của cuốc 3 km:**
   - Cước gốc 3 km: `12.000 + 1 × 4.500 = 16.500đ`.
   - Cước ngày mưa: `16.500 × 1,2 = 19.800đ`.
   - Khoản phụ phí mưa: `19.800 - 16.500 =` **`3.300đ`** *(hoặc `16.500 × 0,2 = 3.300đ`)*.

### Bước 2: Chọn cách nào, vì sao (Đúng 3 câu)

Tôi chọn **Cách A** (đặt huy hiệu `Mưa x1.2` nền cam đậm `#C2410C`, chữ trắng `#FFFFFF` nằm ngay trong thẻ cước phí). Cách này đặt lời giải thích biến động giá đúng chỗ người dùng đang đọc tiền cước (vùng thẻ `30%`) mà không xâm phạm màu điểm nhấn `#10B981` của nút đặt xe ở vùng `10%`. Bằng chứng ở Bước 1 cho thấy chỉ duy nhất Cách A đạt chuẩn tương phản WCAG AA với tỷ lệ **`5,18:1`**, trong khi Cách B (`2,26:1`) và Cách C (`2,54:1`) đều trượt ngưỡng `4,5:1`.

- **Tỷ lệ tương phản nút `Xác nhận đặt xe` ở Bước 3:** Chữ `#0F172A` trên nền `#10B981` đạt **`7,04:1`** (**Đạt**).

### Bước 4: Thử với ứng dụng của bạn (Nhãn `Giảm 30%` trên thẻ sản phẩm thương mại điện tử)
- Đặt nhãn `Giảm 30%` trong vùng thẻ `30%`: chữ `#FFFFFF` trên nền `#B91C1C` → Đo đạt **`6,47:1`** (`≥ 4,5:1`).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Chuyển nhãn giảm giá chữ cam nhạt khó đọc trên thẻ món ăn sang huy hiệu nền đậm `#B91C1C` chữ `#FFFFFF` đạt `6,47:1`.
  2. *Mình đã áp dụng ở đâu:* Gom các nhãn trạng thái (`Giảm giá`, `Hết hàng`) vào bên trong thẻ sản phẩm thay vì đặt sát nút `Mua ngay`.
