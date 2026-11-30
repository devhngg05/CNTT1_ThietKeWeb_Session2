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
