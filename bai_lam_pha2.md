# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:** Nguyễn Bảo Huy
- **Lớp:** CNTT1
- **Link repository:** https://github.com/Ngbhuy2711/HCM-K26-CNTT1_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** 

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `height: 300px;` (trong `img { width: 100%; height: 300px; }`) | Ở mọi bề rộng màn hình, tất cả ảnh đều bị cố định chiều cao 300px làm ảnh bị kéo giãn hoặc méo, mất tỉ lệ gốc. | Đổi thành `max-width: 100%; height: auto;` để ảnh co giãn giữ đúng tỉ lệ. |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ khối media query này; từ 768px trở lên `.hero` và `.card` vẫn xếp dọc, ảnh hero vẫn rộng 100%. | Sửa thành `@media (min-width: 768px)`. |
| 3 | `flex-basis: 50%;` (trong `@media (min-width: 1024px)`) | Từ 1024px trở lên, vì `.card-list` có `gap` nên 2 thẻ 50% + `gap` vượt quá 100% chiều ngang, khiến mỗi hàng chỉ còn 1 thẻ bị rớt dòng. | Sửa thành `flex-basis: 48%;` (để chừa khoảng trống cho `gap`). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 1 | 691px | Không |
| 1280px | 2 | 547px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo đã khớp hoàn toàn với yêu cầu ở Mục 4.7: dưới 1024px hiển thị 1 thẻ/hàng, từ 1024px trở lên hiển thị 2 thẻ/hàng và trang không bị cuộn ngang ở mọi bề rộng.
```[cite: 5, 6, 7, 8, 9]
