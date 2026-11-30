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
