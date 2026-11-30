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
