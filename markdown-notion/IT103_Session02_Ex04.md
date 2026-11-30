# [Tên Lớp]_IT103_Session02_Ex04 — Kiểm thang chữ của biên lai điện tử cuối chuyến

- **Mã bài:** `6aebd9796f2da94ee285fa96` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex04`
- **Cước chuyến 12 km giờ cao điểm:** `57.000 × 1,2 = 68.400đ` *(phụ phí `+11.400đ`)*

---

## Khu vực `Report`

### Bước 1 & Bước 2: Tính tỷ lệ hiện tại và chọn Line-height nguyên mới

| Tầng | Cỡ chữ | LH hiện tại | Tỷ lệ cũ (`LH/Cỡ`) | Ngưỡng chuẩn | Kết luận cũ | Khoảng hợp lệ (px) | LH mới đã chọn |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **H1** | `32px` | `36px` | **`1,13`** *(1,125)* | `1,20 – 1,35` | **Trượt** | `38,4 → 43,2` (`39–43px`) | **`40px`** *(1,25×)* |
| **H2** | `24px` | `40px` | **`1,67`** | `1,20 – 1,35` | **Trượt** | `28,8 → 32,4` (`29–32px`) | **`32px`** *(1,33×)* |
| **H3** | `20px` | `28px` | **`1,40`** | `1,20 – 1,35` | **Trượt** | `24,0 → 27,0` (`24–27px`) | **`26px`** *(1,30×)* |
| **Body** | `16px` | `20px` | **`1,25`** | `1,40 – 1,60` | **Trượt** | `22,4 → 25,6` (`23–25px`) | **`24px`** *(1,50×)* |
| **Caption** | `12px` | `12px` | **`1,00`** | `1,40 – 1,60` | **Trượt** | `16,8 → 19,2` (`17–19px`) | **`18px`** *(1,50×)* |

- **Font sử dụng ở Bước 3:** Họ chính `Inter` (`H1–Body`) + `Roboto Mono` cho dòng Caption `Mã chuyến GR-20108K`.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Hóa đơn cước Internet)
- **3 tầng chữ & phép tính:**
  1. Tổng tiền `28px Bold` *(trên 16px)*: `28 × 1,2 = 33,6` đến `28 × 1,35 = 37,8` → chọn **`36px`** (`1,29×`).
  2. Gói cước `16px Regular` *(≤ 16px)*: `16 × 1,4 = 22,4` đến `16 × 1,6 = 25,6` → chọn **`24px`** (`1,50×`).
  3. Mã giao dịch `12px Monospace` *(≤ 16px)*: `12 × 1,4 = 16,8` đến `12 × 1,6 = 19,2` → chọn **`18px`** (`1,50×`).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Tăng line-height cho dòng mã giao dịch và chú thích `12px` trên hóa đơn điện tử lên `18px` để không dính dấu và đọc rõ qua điện thoại.
  2. *Mình đã áp dụng ở đâu:* Đưa line-height tiêu đề `24px–32px` về khoảng `1,25–1,33×` để cụm tổng tiền cô đọng, bắt mắt ngay đầu biên lai.
