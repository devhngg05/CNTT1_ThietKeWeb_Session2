# [Tên Lớp]_IT103_Session02_Ex03 — Rà soát chữ trên màn hình tóm tắt chuyến đi

- **Mã bài:** `6aebd9796f2da94ee285fa89` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex03`
- **Cước cuốc 7 km mưa:** `(12.000 + 5 × 4.500) × 1,2 = 34.500 × 1,2 = 41.400đ`

---

## Khu vực `Report`

### Bước 1: Tìm lỗi đặt chữ trên màn hình hiện tại (5 lỗi chi tiết)

1. **Tiêu đề `Chuyến đi của bạn`:** Dùng font `Pacifico` (Display viết tay rườm rà, khó đọc dấu tiếng Việt) → Đổi sang font không chân `Inter 24px Bold`.
2. **Số tiền `41.400đ`:** Dùng `Playfair Display` (font Serif/Display cấm dùng cho dữ liệu số) và để `16px Regular` ngang bằng chữ thường nên không nổi bật → Đưa lên Tầng 1 với `Inter 24px Bold`.
3. **Số lượng họ font:** Sử dụng tới 4 họ font khác nhau (`Pacifico`, `Playfair Display`, `Open Sans`, `Work Sans`), vượt giới hạn tối đa 2 họ chính + 1 Monospace → Thống nhất dùng `Inter` + `Roboto Mono`.
4. **Line-height toàn bộ 5 dòng:** Đều đặt `16px / 16px` (tỷ lệ `1,0×`) khiến dấu mũ và dấu thanh tiếng Việt dính chồng lên nhau → Tăng lên `1,25×` cho Tầng 1 và `1,50×` cho Tầng 2–5.
5. **Biển số `51F-088.10`:** Dùng `Open Sans` thường khiến số `0` và chữ `O` dễ nhìn nhầm → Đổi sang font đơn cách `Roboto Mono 16px`.

### Bước 2: Bảng 5 tầng chữ chuẩn & Phép tính Line-height

| Tầng | Nội dung áp dụng | Font & Độ đậm | Cỡ chữ | Phép tính Line-height | Line-height chọn |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **Tầng 1** | Tiêu đề & Giá `41.400đ` | `Inter Bold` | `24px` | `24 × 1,25 = 30` *(thuộc 1,2 – 1,35)* | **`30px`** |
| **Tầng 2** | Tên tài xế `Nguyễn Trọng Nghĩa` | `Inter SemiBold` | `16px` | `16 × 1,50 = 24` *(thuộc 1,4 – 1,6)* | **`24px`** |
| **Tầng 3** | Địa chỉ đón/đến *(1 dòng + `...`)* | `Inter Regular` | `14px` | `14 × 1,50 = 21` *(thuộc 1,4 – 1,6)* | **`21px`** |
| **Tầng 4** | Thời gian & Ghi chú | `Inter Regular` | `12px` | `12 × 1,50 = 18` *(thuộc 1,4 – 1,6)* | **`18px`** |
| **Tầng 5** | Biển số `51F-088.10` | `Roboto Mono Medium` | `16px` | `16 × 1,50 = 24` *(thuộc 1,4 – 1,6)* | **`24px`** |

### Bước 3: Phân biệt số `0` và chữ `O` trong font Monospace (1 câu)
Trong font Monospace (`Roboto Mono` / `JetBrains Mono`), chữ số `0` có thân hẹp hơn và có nét gạch chéo (hoặc chấm) bên trong lòng, trong khi chữ `O` in hoa bầu tròn rộng và hoàn toàn rỗng ruột nên người dùng phân biệt được ngay tức thì.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Đơn hàng ShopeeFood)
- **3 tầng chữ đã dựng:**
  - Tổng đơn (`22px Bold`, trên 16px): `22 × 1,27 = 27,94` → chọn **`28px`**.
  - Tên món ăn (`15px Regular`, ≤ 16px): `15 × 1,47 = 22,05` → chọn **`22px`**.
  - Ghi chú giờ giao & mã đơn (`12px Monospace`, ≤ 16px): `12 × 1,50 =` **`18px`**.
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Nới line-height dòng tên món và ghi chú tiếng Việt trên đơn hàng ShopeeFood lên `1,47–1,5×` để không còn dính dấu.
  2. *Mình đã áp dụng ở đâu:* Áp dụng font `Roboto Mono` cho mã đơn `#SPF-9018O0` giúp shipper và khách đối chiếu chính xác từng ký tự.
