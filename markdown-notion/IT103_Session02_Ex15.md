# [Tên Lớp]_IT103_Session02_Ex15 — Thiết kế màn hình chia sẻ chuyến đi và nút SOS

- **Mã bài:** `6aebdb516f2da94ee2879192` | **Độ khó:** `EXCELLENT`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex15`

---

## Khu vực `Report`

### Bước 1: Kiểm màu 3 nút bấm & Cước chuyến mẫu
- **Cước chuyến mẫu `6 km`:** `12.000 + 4 × 4.500 =` **`30.000đ`** *(còn 9 phút)*.

| Tên nút bấm | Màu chữ | Màu nền | Chiều cao | Tỷ lệ tương phản WCAG | Kết luận |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. `🔗 Chia sẻ chuyến đi`** | `#FFFFFF` | `#1D4ED8` | `48px` | **`6,70:1`** | **Đạt** (`≥ 4,5:1`) |
| **2. `☎ Gọi tổng đài`** | `#0F172A` | `#E2E8F0` | `48px` | **`14,48:1`** | **Đạt** (`≥ 4,5:1`) |
| **3. `🚨 SOS`** *(độc quyền đỏ)* | `#0F172A` | `#EF4444` | `56px` | **`4,74:1`** | **Đạt** (`≥ 4,5:1`) |

### Bước 2 & Bước 3: Bố cục Z-Pattern & Đo khoảng cách an toàn của nút `SOS`
- **Trật tự 4 điểm neo Z-Pattern trên lưới 4 cột (`375 × 812`):**
  1. **Trên-trái (Cột 1–2):** Lộ trình `12 Bồ Đề → 85 Hàng Nón`, tài xế `Trần Đình Khang`, biển số `30K-108.01` (`Roboto Mono 16px`).
  2. **Trên-phải (Cột 3–4):** Đúng 2 người thân đã nhận chia sẻ (`Mẹ`, `Chị Hạnh`).
  3. **Dưới-trái (`y ≥ 406`):** Nút `Chia sẻ chuyến đi` (`#1D4ED8`) và `Gọi tổng đài` (`#E2E8F0`).
  4. **Dưới-phải cuối luồng (`y = 700px ≥ 406px`, Cột 3–4):** Nút khẩn cấp **`SOS`** in hoa đậm (`#EF4444`).
- **Số đo khoảng cách từ `SOS` tới nút gần nhất (Bước 3):** Cách nút `Gọi tổng đài` **`24px`** theo chiều dọc *(và tách sang Cột 3–4 với rãnh ngang `16px`; cách nút `Chia sẻ chuyến đi` `88px`)* — đảm bảo `≥ 16px` và đúng bội số của 8.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Cài đặt bảo mật Cloud)
- Dựng nút nguy hiểm `⚠ XÓA TÀI KHOẢN` cao `48px`, cách nút `Sao lưu dữ liệu ngay` đúng **`24px`**, chữ `#0F172A` trên nền `#EF4444` đạt **`4,74:1`**.
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Tách nút `Xóa tài khoản` cách xa nút `Sao lưu` tối thiểu `24px` và đưa xuống cuối màn hình để triệt tiêu thao tác bấm nhầm.
  2. *Mình đã áp dụng ở đâu:* Dùng chữ tối `#0F172A` thay vì chữ trắng trên nền đỏ `#EF4444` để đạt chuẩn tương phản AA `4,74:1`.
