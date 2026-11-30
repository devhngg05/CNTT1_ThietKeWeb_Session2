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
