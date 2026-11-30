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
