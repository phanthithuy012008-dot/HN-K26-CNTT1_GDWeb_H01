# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 12
- **Họ tên:**Lê Quang Hào
- **Lớp:**CNTT1
- **Link repository:**https://github.com/phanthithuy012008-dot/HN-K26-CNTT1_GDWeb_H01/edit/main/starter-kit-De12/bai_lam_pha2.md
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**ChatCPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://chatgpt.com/share/6b360ba8-f0a0-83ee-8a96-717ac49a68d8

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file banhxe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)


| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `width: 100%; height: 300px;` | Mọi bề rộng: ảnh bị kéo giãn, méo tỷ lệ. | Đổi thành `max-width: 100%; height: auto;` |
| 2 | `.sidebar { width: auto; }` | Dưới 1024px: sidebar có thể không rộng hết khung chứa. | Đổi thành `width: 100%;` |
| 3 | Media 1024px đặt trước media 768px. | Từ 1024px: quy tắc 768px ghi đè 33.33% thành 48%, khiến chỉ còn 2 thẻ/hàng. | Đặt media 768px trước 1024px và dùng `flex-basis: 31%;` ở 1024px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358.8 | Không |
| 768px | 2 | 331.8 | Không |
| 1280px | 3 | 246 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch đáng kể so với yêu cầu Responsive mobile-first. Các thẻ xe hiển thị lần lượt 1, 2 và 3 thẻ trên mỗi hàng ở các kích thước màn hình tương ứng. Trang không xuất hiện thanh cuộn ngang.
