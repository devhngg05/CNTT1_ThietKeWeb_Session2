# [Tên Lớp]_IT103_Session02_Ex01 — Rà soát màu sắc màn hình xác nhận cuốc xe ngày mưa

- **Mã bài:** `6aebd9246f2da94ee2852b07` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex01`
- **Cước chuyến 5 km trời mưa:** `(12.000 + 3 × 4.500) × 1,2 = 25.500 × 1,2 = 30.600đ`

---

## Khu vực `Report`

### Bước 1: Đo 4 cặp màu hiện tại theo chuẩn WCAG AA

| Cặp cần đo | Chữ | Nền | Ngưỡng AA tối thiểu | Tỷ lệ đo được | Kết luận |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Giá `30.600đ`** *(32px, đậm — chữ lớn)* | `#FACC15` | `#FFFFFF` | `3,00:1` | **`1,53:1`** | **Trượt** |
| **Huy hiệu `Mưa x1.2`** *(12px — chữ thường)* | `#FFFFFF` | `#F59E0B` | `4,50:1` | **`2,15:1`** | **Trượt** |
| **Ghi chú `Đã gồm phụ phí`** *(12px — chữ thường)* | `#94A3B8` | `#FFFFFF` | `4,50:1` | **`2,56:1`** | **Trượt** |
| **Nút `Xác nhận đặt xe`** *(16px — chữ thường)* | `#FFFFFF` | `#10B981` | `4,50:1` | **`2,54:1`** | **Trượt** |

### Bước 2: Bảng tỷ lệ 4 cặp màu sau khi sửa & Phân bổ 60-30-10

| Thành phần sau khi sửa | Chữ mới | Nền mới | Thông số chữ ghi chú trên FigJam | Tỷ lệ mới | Kết luận |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **Giá `30.600đ`** | `#0F172A` | `#FFFFFF` | `Inter 32px Bold / line-height 40px` | **`17,85:1`** | **Đạt** |
| **Huy hiệu `Mưa x1.2`** | `#FFFFFF` | `#C2410C` | `Inter 12px Bold / line-height 18px` | **`5,18:1`** | **Đạt** |
| **Ghi chú `Đã gồm phụ phí`** | `#475569` | `#FFFFFF` | `Inter 12px Regular / line-height 18px` | **`7,58:1`** | **Đạt** |
| **Nút `Xác nhận đặt xe`** | `#0F172A` | `#10B981` | `Inter 16px Bold / line-height 24px` | **`7,04:1`** | **Đạt** |
| **Nút `Hủy chuyến`** *(Outlined)* | `#64748B` | `#F8FAFC` *(trong suốt)* | `Inter 16px SemiBold / viền 1.5px #64748B` | **`4,55:1`** | **Đạt** |

- **Chia tỷ lệ 60-30-10:** `60%` nền sáng `#F8FAFC` (kèm khối lộ trình `#E2E8F0`) • `30%` thẻ cước phí `#FFFFFF` • `10%` nút điểm nhấn `#10B981`.

### Bước 3 (Điểm cộng +10đ): Thử với ứng dụng của bạn (Màn hình Thanh toán hóa đơn điện trên Ví MoMo)

- **Bảng màu 60-30-10:** `60%` nền `#F8FAFC` | `30%` thẻ hóa đơn `#FFFFFF` | `10%` nút hành động `#1D4ED8`.
- **Đo 2 cặp chữ và nền:**
  1. Số tiền hóa đơn `#0F172A` trên nền thẻ `#FFFFFF` = **`17,85:1`** → **Đạt**.
  2. Chữ nút `Thanh toán ngay` `#FFFFFF` trên nền `#1D4ED8` = **`6,70:1`** → **Đạt**.
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Đổi nền màn hình Thanh toán hóa đơn điện trên ví MoMo sang `#F8FAFC` (60%) và thẻ trắng `#FFFFFF` (30%) để dễ đọc dưới nắng gắt.
  2. *Mình đã áp dụng ở đâu:* Gom toàn bộ sắc nhấn `#1D4ED8` (10%) vào duy nhất nút `Thanh toán ngay` và hạ nút `Để sau` xuống Outlined `#64748B` không nền.

---

## Khu vực `Design` (Đã dựng đầy đủ trên bản vẽ SVG/FigJam)
- Khung chính `375 × 812 px` (kẻ lưới 4 cột, lề `16px`, rãnh `16px`): vùng nền `60%` `#F8FAFC`, thẻ cước `343 × 232 px` (`30%` `#FFFFFF`) chứa huy hiệu `Mưa x1.2` (`#C2410C`), nút `Xác nhận đặt xe` cao `48px` (`10%` `#10B981`) và nút `Hủy chuyến` Outlined `#64748B` cách `16px`.
- Khung phụ Bước 3 (+10đ): Màn hình Thanh toán hóa đơn Ví điện tử theo đúng tỷ lệ `60-30-10`.
