# Tổng hợp 15 Bài tập về nhà — Session 02: Nguyên lý thị giác


---

> Chuẩn hóa trọn bộ `IT103_Session02_Ex01` → `IT103_Session02_Ex15`: khu vực `Design` (khung `375 × 812`, lưới 4 cột, số đo `px`, chú thích font/size/line-height/mã màu) và khu vực `Report` (WCAG 2.1 chính xác tới 2 chữ số thập phân).


---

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


---

# [Tên Lớp]_IT103_Session02_Ex02 — Đo lại tương phản khi chuyển màn hình sang chế độ ban đêm

- **Mã bài:** `6aebd9246f2da94ee2852b0c` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex02`
- **Cước cuốc 8 km mưa:** `(12.000 + 6 × 4.500) × 1,2 = 39.000 × 1,2 = 46.800đ`

---

## Khu vực `Report`

### Bước 1: Đo 5 cặp màu hiện tại của chế độ ban đêm (Ngưỡng AA chữ thường `≥ 4,50:1`)

| Thành phần chữ | Màu chữ cũ | Nền phía sau | Tỷ lệ đo được | Kết luận |
| :--- | :---: | :---: | :---: | :---: |
| **1. Chữ chính trên thẻ** | `#F8FAFC` | `#1E293B` | **`13,98:1`** | **Đạt** |
| **2. Chữ phụ `Tài xế đang đến`** | `#64748B` | `#1E293B` | **`3,07:1`** | **Trượt** |
| **3. Dòng phụ phí `Mưa x1.2`** | `#C2410C` | `#1E293B` | **`2,82:1`** | **Trượt** |
| **4. Liên kết `Xem chi tiết`** | `#2563EB` | `#0F172A` | **`3,45:1`** | **Trượt** |
| **5. Chữ nút `Xác nhận`** | `#0F172A` | `#10B981` | **`7,04:1`** | **Đạt** |

### Bước 2: Sửa các cặp trượt (chỉ tăng độ sáng, giữ nguyên sắc cam / xanh dương và 3 màu nền)

| Thành phần | Màu chữ mới | Nền giữ nguyên | Tỷ lệ mới | Ghi chú thị giác |
| :--- | :---: | :---: | :---: | :--- |
| **Chữ chính trên thẻ** | `#E2E8F0` *(hoặc giữ `#F8FAFC`)* | `#1E293B` | **`11,87:1`** | Dùng tông sáng dịu `#E2E8F0` tránh gây chói lóa ban đêm |
| **Chữ phụ `Tài xế đang đến`** | `#CBD5E1` | `#1E293B` | **`9,85:1`** | **Đạt** (`≥ 4,5:1`) |
| **Dòng phụ phí `Mưa x1.2`** | `#FB923C` | `#1E293B` | **`6,46:1`** | **Đạt** — giữ nguyên sắc cam, tăng độ sáng |
| **Liên kết `Xem chi tiết`** | `#60A5FA` | `#0F172A` | **`7,02:1`** | **Đạt** — giữ nguyên sắc xanh dương, tăng độ sáng |
| **Chữ nút `Xác nhận`** | `#0F172A` | `#10B981` | **`7,04:1`** | **Đạt** — giữ nguyên |

### Bước 3: Giải thích (Đúng 2 câu)

Những màu chữ đậm đạt tương phản cao trên nền sáng ban ngày (như cam đậm `#C2410C` hay xanh đậm `#2563EB`) vốn có độ chói thấp nên khi chuyển sang nền tối sẽ bị chìm vào nền và rớt xuống dưới ngưỡng `4,5:1`. Do mắt người dễ bị đánh lừa bởi độ sáng đèn màn hình trong phòng kín và sự chủ quan thị giác, việc đo lại bằng công thức tương phản WCAG là bắt buộc để đảm bảo tài xế đọc rõ trong mọi điều kiện thiếu sáng.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Biến động số dư Ngân hàng số)

- **3 cặp ban ngày trên nền `#FFFFFF`:** Chữ tiền `#0F172A` (`17,85:1` Đạt), Link PDF `#1D4ED8` (`6,70:1` Đạt), Trạng thái chờ `#B45309` (`5,02:1` Đạt).
- **Đổi sang thẻ tối `#1E293B`:** `#E2E8F0/#1E293B` = `11,87:1` (**Đạt**); `#1D4ED8/#1E293B` = `2,18:1` (**Trượt**) → sửa thành `#93C5FD` đạt **`8,11:1`**; `#B45309/#1E293B` = `2,91:1` (**Trượt**) → sửa thành `#FCD34D` đạt **`10,15:1`**.
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Đổi màu link `"Tải biên lai PDF"` từ `#1D4ED8` sang `#93C5FD` khi chuyển sang giao diện tối trên ứng dụng ngân hàng.
  2. *Mình đã áp dụng ở đâu:* Hạ chữ trắng tinh `#FFFFFF` xuống `#E2E8F0` cho danh sách giao dịch ban đêm để không gây mỏi mắt.


---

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


---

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


---

# [Tên Lớp]_IT103_Session02_Ex05 — Sửa lưới và khoảng cách màn hình chi tiết chuyến đi

- **Mã bài:** `6aebd9c96f2da94ee2865ae8` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex05`

---

## Khu vực `Report`

### Bước 1: Tìm các giá trị sai ở 2 bảng (Liệt kê đủ 10 giá trị sai)

| Hạng mục kiểm tra | Giá trị hiện tại (Sai) | Giá trị đúng chuẩn | Lý do hiệu chỉnh |
| :--- | :---: | :---: | :--- |
| **1. Điện thoại 375px — Số cột** | `12` | **`4 cột`** | Theo chuẩn lưới điện thoại 4 cột |
| **2. Điện thoại 375px — Lề** | `20px` | **`16px`** | Chuẩn lề mobile `16px` (bội số của 8) |
| **3. Điện thoại 375px — Rãnh** | `10px` | **`16px`** | Chuẩn rãnh `16px` (bội số của 8) |
| **4. Máy tính bảng 768px — Số cột** | `6` | **`8 cột`** | Theo chuẩn lưới tablet 8 cột |
| **5. Máy tính bảng 768px — Lề** | `30px` | **`24px`** | Chuẩn lề tablet `24px` (bội số của 8) |
| **6. Máy tính bảng 768px — Rãnh** | `12px` | **`16px`** | Chuẩn rãnh `16px` (bội số của 8) |
| **7. Đệm trong thẻ cước phí** | `7px` | **`8px`** *(hoặc `16px`)* | Làm tròn bội số của 8 gần nhất của `7` là `8px` |
| **8. Khoảng cách thẻ tài xế – thẻ cước** | `11px` | **`8px`** *(hoặc `16px`)* | Làm tròn bội số của 8 gần nhất của `11` là `8px` |
| **9. Khoảng cách thanh trên – thẻ đầu** | `13px` | **`16px`** | Làm tròn bội số của 8 gần nhất của `13` là `16px` |
| **10. Chiều cao nút Đánh giá chuyến** | `45px` | **`48px`** | Làm tròn bội số của 8 gần nhất của `45` là `48px` |

### Bước 2: Tính kích thước vùng nội dung và cột trên Điện thoại `375px`

1. **Vùng nội dung (Content Area):** `375 - (16 × 2) = 375 - 32 = 343px`.
2. **Bề rộng 1 cột:** `(343 - 3 × 16) ÷ 4 = (343 - 48) ÷ 4 = 295 ÷ 4 = 73,75px`.
3. **Bề rộng nút rộng 2 cột (`Đánh giá chuyến`):** `(73,75 × 2) + 16 = 147,5 + 16 = 163,5px`.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Chi tiết đơn hàng Shopee/Tiki)
- **Đặt 3 phần tử trên lưới 4 cột (`375px`, khoảng cách bội số của 8):**
  - Phần tử 1: `Thẻ sản phẩm` trải **Cột 1 → Cột 4** (`343px`, cao `112px`, đệm `16px`).
  - Phần tử 2: Nút `Chat Shop` đặt tại **Cột 1 → Cột 2** (`163,5px`, cao `48px`, cách thẻ trên `16px`).
  - Phần tử 3: Nút `Mua lại` đặt tại **Cột 3 → Cột 4** (`163,5px`, cao `48px`, cách nút trái đúng rãnh `16px`).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Căn lại 2 nút `Chat Shop` và `Mua lại` trên màn hình đơn hàng Shopee vào đúng cặp cột `1–2` và `3–4` với rãnh `16px` ở giữa.
  2. *Mình đã áp dụng ở đâu:* Đưa toàn bộ chiều cao nút và khoảng cách dọc từ các số lẻ (`45px`, `13px`) về hệ thống `8pt` (`48px`, `16px`, `24px`).


---

# [Tên Lớp]_IT103_Session02_Ex06 — Rà soát phân cấp thị giác và hướng quét mắt màn hình kết thúc chuyến

- **Mã bài:** `6aebd9c96f2da94ee2865af1` | **Độ khó:** `EASY`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex06`
- **Cước chuyến 6 km mưa:** `30.000 × 1,2 = 36.000đ`

---

## Khu vực `Report`

### Bước 1: Tìm 4 lỗi phân cấp thị giác và mô hình quét mắt

1. **Góc trên-phải (`Tổng tiền 36.000đ` chữ `12px` xám nhạt):** Vi phạm nguyên lý **Kích thước** và **Độ tương phản** → Tuấn không nhận ra ngay số tiền phải thanh toán khi xe dừng.
2. **Giữa màn hình (4 nút `Thanh toán`, `Đánh giá`, `Chia sẻ`, `Hóa đơn` cùng cỡ, cùng màu):** Vi phạm nguyên lý **Độ tương phản**, **Kích thước** và **Vị trí** → Hành động chính `Thanh toán` bị chìm giữa các nút phụ khiến Tuấn thường xuyên bấm nhầm.
3. **Khoảng cách giữa 4 nút (`4px`):** Vi phạm nguyên lý **Khoảng trắng** và quy tắc bội số của 8 → Vùng chạm quá sát gây thao tác nhầm.
4. **Danh sách `5 chuyến gần đây` (dùng `Z-Pattern`, khoảng cách `0px`):** Áp dụng sai mô hình quét mắt (danh sách nhiều dòng phải dùng **F-Pattern**) và thiếu khoảng trắng phân tách → Mắt không thể quét dọc để đối chiếu lộ trình và giá.

### Bước 3: Tính tổng chiều cao danh sách 5 chuyến gần đây
- Danh sách gồm **5 hàng** (mỗi hàng cao `56px`) và **4 khoảng cách giữa các hàng** (mỗi khoảng `8px`):
  `Tổng chiều cao = (5 × 56) + (4 × 8) = 280 + 32 = 312px`.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Chốt đặt vé xem phim CGV)
- **Thông tin ưu tiên cao nhất:** Tổng tiền vé `240.000đ` *(làm nổi bằng **Kích thước** `32px Bold` và **Vị trí** góc dưới-trái)*.
- **Hành động chính:** Nút `Đặt vé ngay` *(làm nổi bằng **Độ tương phản** nền `#10B981` chữ `#0F172A`, cao `48px`, đặt ở điểm chốt Z-Pattern góc dưới-phải, cách nút phụ **Khoảng trắng** `16px`)*.
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Đưa tổng tiền vé `240.000đ` lên cỡ `32px Bold` đặt ngay cạnh trái nút `Đặt vé ngay` ở thanh chốt đơn cuối màn hình CGV.
  2. *Mình đã áp dụng ở đâu:* Chuyển danh sách lịch sử vé đã mua sang bố cục `F-Pattern` (mỗi hàng `56px`, cách nhau `8px`, cột giá căn thẳng phải).


---

# [Tên Lớp]_IT103_Session02_Ex07 — Thiết kế bảng màu sáng và tối cho màn hình chờ tài xế

- **Mã bài:** `6aebda0e6f2da94ee286887e` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex07`
- **Cước cuốc 3 km mưa:** `16.500 × 1,2 = 19.800đ`

---

## Khu vực `Report`

### Bước 1: Bảng màu 8 cặp Chữ / Nền ở Chế độ Sáng và Chế độ Tối

| Thành phần | Chế độ Sáng (Chữ / Nền) | Tỷ lệ Sáng | Chế độ Tối (Chữ / Nền) | Tỷ lệ Tối | Kết luận |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Chữ chính trên thẻ** | `#0F172A` / `#FFFFFF` | **`17,85:1`** | `#E2E8F0` / `#1E293B` | **`11,87:1`** | **Đạt cả 2** |
| **2. Huy hiệu `Mưa x1.2`** | `#FFFFFF` / `#C2410C` | **`5,18:1`** | `#0F172A` / `#FB923C` | **`7,89:1`** | **Đạt cả 2** |
| **3. Chữ nút `Gọi tài xế`** | `#FFFFFF` / `#2563EB` | **`5,17:1`** | `#FFFFFF` / `#2563EB` | **`5,17:1`** | **Đạt cả 2** |
| **4. Chữ & viền `Hủy chuyến`** | `#B91C1C` / `#FFFFFF` | **`6,47:1`** | `#FCA5A5` / `#1E293B` | **`7,71:1`** | **Đạt cả 2** |

### Bước 3: Kiểm tra quy tắc 60-30-10 (2 dòng)
- **Chế độ Sáng:** `60%` nền chính `#F8FAFC` kết hợp mảng bản đồ phẳng `#E2E8F0`; `30%` thẻ thông tin tài xế `#FFFFFF`; `10%` nút điểm nhấn duy nhất `Gọi tài xế` `#2563EB`.
- **Chế độ Tối:** `60%` nền chính `#0F172A` kết hợp mảng bản đồ phẳng `#1E293B`; `30%` thẻ thông tin `#1E293B` (tách bằng viền mảnh `#64748B`); `10%` nút điểm nhấn duy nhất `Gọi tài xế` `#2563EB`.

### Bước 4: Thử với ứng dụng của bạn (Màn hình Theo dõi bưu tá Giao Hàng Nhanh)
- **Chế độ Sáng (trên thẻ `#FFFFFF`):** Chữ chính `#0F172A` (`17,85:1` Đạt), Chữ phụ `#475569` (`7,58:1` Đạt), Nút Gọi `#FFFFFF` trên `#0369A1` (`5,93:1` Đạt).
- **Chế độ Tối (trên thẻ `#1E293B`):** Chữ chính `#E2E8F0` (`11,87:1` Đạt), Chữ phụ `#CBD5E1` (`9,85:1` Đạt), Nút Gọi `#0F172A` trên `#38BDF8` (`8,33:1` Đạt).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Thiết kế nút cảnh báo `Hủy đơn giao` dạng Outlined (`#B91C1C` nền sáng / `#FCA5A5` nền tối) có nhãn chữ rõ ràng để không lấn át nút chính `Gọi bưu tá`.
  2. *Mình đã áp dụng ở đâu:* Bổ sung đường viền mảnh `#64748B` bao quanh thẻ thông tin ở Dark Mode để phân tách rõ thẻ `#1E293B` khỏi nền bản đồ phẳng.


---

# [Tên Lớp]_IT103_Session02_Ex08 — Thiết kế hệ thống chữ cho màn hình hóa đơn chuyến đi

- **Mã bài:** `6aebda0e6f2da94ee2868896` | **Độ khó:** `MEDIUM`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex08`
- **Cước chuyến 12 km giờ cao điểm:** `57.000 × 1,2 = 68.400đ` *(phụ phí `+11.400đ`)*

---

## Khu vực `Report`

### Bước 1: Gán 8 nội dung bắt buộc vào hệ thống 5 tầng chữ & Phép tính Line-height

*(Họ font chọn: `Inter` cho giao diện chính + `Roboto Mono` cho dữ liệu định danh; tiêu đề màn hình đặt ở `H2 24px Bold / LH 30px`)*

| STT | Nội dung bắt buộc | Tầng chữ gán | Font & Độ đậm | Cỡ chữ | Phép tính & Line-height |
| :-: | :--- | :---: | :--- | :---: | :--- |
| **1** | Tổng thanh toán: `68.400đ` | **H1** | `Inter Bold` | `32px` | `32 × 1,25 =` **`40px`** *(ngưỡng 1,2–1,35)* |
| **2** | `Cước 12 km: 57.000đ` | **Body** | `Inter Regular` | `16px` | `16 × 1,50 =` **`24px`** *(tiền gióng thẳng phải)* |
| **3** | `Phụ phí giờ cao điểm x1.2: +11.400đ` | **Body** | `Inter Regular` | `16px` | `16 × 1,50 =` **`24px`** *(tiền gióng thẳng phải)* |
| **4** | `85 Hàng Nón đến Sân bay Nội Bài` | **Body** | `Inter Regular` | `16px` | `16 × 1,50 =` **`24px`** *(tối đa 2 dòng)* |
| **5** | Tên tài xế: `Lê Quang Minh` | **H3** | `Inter SemiBold` | `20px` | `20 × 1,30 =` **`26px`** *(ngưỡng 1,2–1,35)* |
| **6** | Biển số xe: `30K-108.01` | **Body (Mono)** | `Roboto Mono Bold` | `16px` | `16 × 1,50 =` **`24px`** *(ngưỡng 1,4–1,6)* |
| **7** | Mã chuyến: `GR-20108K` | **Body (Mono)** | `Roboto Mono Bold` | `16px` | `16 × 1,50 =` **`24px`** *(ngưỡng 1,4–1,6)* |
| **8** | `Hóa đơn điện tử đã gửi về email của bạn` | **Caption** | `Inter Regular` | `12px` | `12 × 1,50 =` **`18px`** *(ngưỡng 1,4–1,6)* |

### Bước 3: Phân tích mã định danh `GR-20108K` bằng font Monospace
- Chuỗi `GR-20108K` dài **9 ký tự**, trong đó có **3 ký tự dễ nhầm** thuộc nhóm `(0, O, 1, I)`:
  - Hai chữ số **`0`** (ở vị trí ký tự thứ 5 và thứ 7).
  - Một chữ số **`1`** (ở vị trí ký tự thứ 6).

### Bước 4: Thử với ứng dụng của bạn (Hóa đơn tiền điện EVN trên Ví điện tử)
- **Gán 4 nội dung thật vào 4 tầng:**
  1. Tổng tiền `642.000đ` → **H1** (`32px Bold / LH 40px`).
  2. Tên khách hàng `Trần Quốc Tuấn` → **H3** (`20px SemiBold / LH 26px`).
  3. Sản lượng `245 kWh` → **Body** (`16px Regular / LH 24px`).
  4. Mã khách hàng `PE0100I809` & ghi chú SMS → **Caption** (`12px Roboto Mono / LH 18px`).
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Căn trái tên các bậc thang điện và gióng thẳng phải toàn bộ cột số tiền trên màn hình hóa đơn EVN.
  2. *Mình đã áp dụng ở đâu:* Đổi mã khách hàng `PE0100I809` sang font `Roboto Mono` để tránh gõ nhầm chữ `I` với số `1`.


---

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


---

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


---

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


---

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


---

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


---

# [Tên Lớp]_IT103_Session02_Ex14 — Thiết kế màn hình lịch sử chuyến đi

- **Mã bài:** `6aebdafa6f2da94ee2874731` | **Độ khó:** `EXCELLENT`
- **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex14`

---

## Khu vực `Report`

### Bước 1: Tính cước 5 chuyến đi và Tổng chi tiêu

| STT | Thời gian | Lộ trình | Quãng đường & Mưa | Phép tính cước phí | Thành tiền |
| :-: | :--- | :--- | :---: | :--- | ---: |
| **1** | `07/11 08:10` | Trần Duy Hưng → Keangnam | `4 km` (Không) | `12.000 + 2 × 4.500` | **`21.000đ`** |
| **2** | `06/11 17:30` | Hồ Gươm → Ga Hà Nội | `3 km` (**Có `x1.2`**) | `(12.000 + 1 × 4.500) × 1,2` | **`19.800đ`** |
| **3** | `05/11 12:05` | Times City → Royal City | `5 km` (Không) | `12.000 + 3 × 4.500` | **`25.500đ`** |
| **4** | `04/11 05:20` | Mỹ Đình → Sân bay Nội Bài | `28 km` (Không) | `12.000 + 26 × 4.500` | **`129.000đ`** |
| **5** | `03/11 09:00` | Văn Miếu → Bờ Hồ | `2 km` (Không) | `12.000 + 0 × 4.500` | **`12.000đ`** |
| — | **Tổng chi** | **Cả 5 chuyến trong tháng** | — | `21k + 19,8k + 25,5k + 129k + 12k` | **`207.300đ`** |

### Bước 3: Kiểm thử lộ trình dài & Chiều cao danh sách
- **Tổng chiều cao danh sách 5 hàng:** `(5 × 56px) + (4 × 8px) = 280 + 32 =` **`312px`**.
- Khi gặp tên lộ trình rất dài, chuỗi tự ngắt bằng `...` ở tối đa 2 dòng nên chiều cao hàng vẫn khóa cứng ở **`56px`**.

### Bước 4: Thử với ứng dụng của bạn (Lịch sử đặt cơm trưa ShopeeFood)
- Dựng 4 hàng theo F-Pattern (mỗi hàng `56px`, cách nhau `8px` → cao `248px`), cột giá căn thẳng phải.
- **2 dòng `"Mình đã áp dụng ở đâu"`:**
  1. *Mình đã áp dụng ở đâu:* Thay đường kẻ phân cách xám đen giữa các giao dịch bằng các thẻ nền dịu `#F8FAFC` bo góc cách nhau `8px`.
  2. *Mình đã áp dụng ở đâu:* Neo tổng chi tiêu tháng `32px Bold` ở đầu màn hình và gióng thẳng cột tiền bên phải để mắt quét dọc cực nhanh.


---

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
