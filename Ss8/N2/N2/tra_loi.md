# Tra loi

| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 35 px, 35 px |
| Chiều cao tính đến viền | 162 px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

Nếu bỏ quy tắc `box-sizing: border-box`, thẻ rộng 367 px vì `width: 20rem` chỉ áp dụng cho vùng nội dung, còn cần cộng thêm 40 px đệm ngang và 7 px viền ngang.

Ở Cỡ chữ Lớn, `1rem` tăng từ 16 px lên 20 px, nên `20rem` được trình duyệt tính thành 400 px và thẻ vượt khung 390 px.
