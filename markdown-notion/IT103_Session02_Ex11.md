# [Tên Lớp]_IT103_Session02_Ex11 — So sánh cách đặt font cho biển số xe và mã chuyến

- **Mã bài:** `6aebdaae6f2da94ee286f4cc` | **Độ khó:** `GOOD`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex11`

---

## Khu vực `Report`

### Bước 1: Trả lời 3 câu hỏi

1. **Câu 1 (Đếm ký tự mã `GR-70I0O1`):** Mã `GR-70I0O1` gồm **9 ký tự**, trong đó có **5 ký tự dễ nhầm** thuộc nhóm `(0, O, 1, I)`: hai chữ số `0` (vị trí 5, 7), một chữ `I` (vị trí 6), một chữ `O` (vị trí 8) và một chữ số `1` (vị trí 9).
2. **Câu 2 (Cách phân biệt được cả hai cặp):** Duy nhất **Cách B (`Roboto Mono`)** phân biệt được cả hai cặp (`0` vs `O` và `1` vs `I`) và hỗ trợ đủ dấu tiếng Việt.
3. **Câu 3 (Tính line-height ở 3 cỡ chữ):**
   - Cỡ `12px` *(nhóm `≤ 16px`, nhân `1,4 – 1,6`)*: `12 × 1,50 =` **`18px`**.
   - Cỡ `16px` *(nhóm `≤ 16px`, nhân `1,4 – 1,6`)*: `16 × 1,50 =` **`24px`**.
   - Cỡ `24px` *(nhóm `> 16px`, nhân `1,2 – 1,35`)*: `24 × 1,25 =` **`30px`**.

### Bước 2: Chọn cách nào, vì sao (Đúng 3 câu)

Tôi chọn **Cách B (`Roboto Mono`)** để hiển thị biển số xe `59X1-123.45` và mã chuyến đi. Kiểu chữ đơn cách này thiết kế nét gạch chéo trong lòng số `0` và chân đế rõ cho chữ `I` / số `1`, giúp khách đối chiếu xe ngoài phố hoặc đọc mã qua điện thoại cho tổng đài nhanh chóng mà không lỗi dấu tiếng Việt. Bằng chứng ở Bước 1 cho thấy mã `GR-70I0O1` có tới **5/9 ký tự dễ nhầm**, và bảng kết quả xác nhận chỉ duy nhất Cách B phân biệt được trọn vẹn cả hai cặp ký tự này.

### Bước 4: Thử với ứng dụng của bạn (Mã vận đơn `GHTK-10I8O01`)
- Gõ bằng `Roboto Mono`: Tách bạch rõ 6 ký tự dễ nhầm (`1`, `0`, `I`, `O`, `0`, `1`).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Đổi font mã vận đơn `GHTK-10I8O01` và mã thẻ cào điện thoại sang `Roboto Mono` để đọc/nhập chính xác ngay lần đầu.
  2. *Mình đã áp dụng ở đâu:* Thiết lập line-height `24px` cho mã định danh `16px` để thoáng dòng khi đặt cạnh nhãn tiếng Việt.
