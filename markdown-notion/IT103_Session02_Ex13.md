# [Tên Lớp]_IT103_Session02_Ex13 — Thiết kế màn hình đặt xe với điểm đón và điểm đến

- **Mã bài:** `6aebdafa6f2da94ee2874728` | **Độ khó:** `EXCELLENT`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex13`

---

## Khu vực `Report`

### Bước 1: Tính cước ba cuốc xe mẫu

1. **Cuốc `4 km` (khô):** `12.000 + (4 - 2) × 4.500 = 12.000 + 9.000 =` **`21.000đ`**.
2. **Cuốc `28 km` (khô):** `12.000 + (28 - 2) × 4.500 = 12.000 + 117.000 =` **`129.000đ`**.
3. **Cuốc `10 km` (mưa `×1,2`):** `(12.000 + (10 - 2) × 4.500) × 1,2 = 48.000 × 1,2 =` **`57.600đ`**.

### Bước 2 & Bước 3: Thuyết minh đạt đủ 5 tiêu chí Checklist & Kiểm thử địa chỉ dài
- **Khung & Lưới:** `375 × 812 px`, lưới 4 cột (`lề 16px, rãnh 16px`), chiều cao khối theo bước nhảy `8pt` (`48px, 64px, 80px, 152px`).
- **Màu sắc:** Bản đồ phẳng `#E2E8F0` ghi chữ `Bản đồ`; duy nhất nút `Tìm xe` dùng `#10B981` với chữ `#0F172A` đạt **`7,04:1`**.
- **3 tầng chữ:** Tiêu đề `24px Bold / LH 32px`; Nội dung `16px Regular / LH 24px`; Ghi chú `12px Regular / LH 18px`.
- **Kiểm thử địa chỉ dài (Bước 3):** Khi cả điểm đón và điểm đến dài hơn 2 dòng, ô nhập chỉ giãn từ `64px` lên tối đa `80px` (2 dòng) và tự ngắt bằng `...`, giữ nút `Tìm xe` cố định tại `y = 732px` trong vùng chạm ngón cái.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Tìm phòng khách sạn Traveloka)
- 4 phần tử trên lưới 4 cột (`375px`), một màu nhấn duy nhất `#2563EB` cho nút `Tìm phòng` (`#FFFFFF / #2563EB = 5,17:1 ≥ 4,5:1`).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Giới hạn ô nhập địa điểm khách sạn trên Traveloka tối đa 2 dòng kèm dấu `...` để nút `Tìm phòng` không bao giờ bị đẩy khuất.
  2. *Mình đã áp dụng ở đâu:* Sắp xếp ô Điểm đến, Ngày ở và 3 tìm kiếm gần đây thẳng mép trái `x = 16px` theo đúng F-Pattern.
