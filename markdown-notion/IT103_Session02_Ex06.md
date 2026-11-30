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
