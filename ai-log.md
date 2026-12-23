# Nhật ký giao việc – Ex11

## 1. Lời giao đã dùng

Lần 1 · Agent Codex `kiemtra` mở phiên mới, không kế thừa hội thoại trước. Không đính kèm bài làm hoặc đáp án.

### Lời giao nguyên văn

```text
Thư mục làm việc của bạn là D:\Rikkei\ADV\SS5\starter-booking-app. Chỉ đọc trong thư mục này.

Dựa trên các quy ước hiện có trong dự án, hãy trả lời
3 câu hỏi dưới đây. Chỉ trả lời, không sửa bất kỳ file nào.

1. Khi làm màn Phòng họp, cần dùng mã màu chính nào
và hiển thị ngày theo mẫu nào? Cho một ví dụ về ngày.

2. Khi người dùng hủy lịch, dòng dữ liệu của lịch đó
được xử lý thế nào và cần ghi vào trường nào?

3. Khi đổi giờ, nếu khung giờ mới trùng với một lịch khác
trong cùng phòng, API cần trả mã HTTP nào?

Hãy chỉ rõ nguồn quy ước mà bạn sử dụng để trả lời.
```

### Trả lời nguyên văn

1. Màn Phòng họp dùng màu chính `#b3121b`. Ngày hiển thị theo mẫu `Tên thứ, dd/MM`, ví dụ **Thứ Hai, 14/12**. Nguồn `AGENTS.md` dòng 8–9 và `src/formatDate.js` dòng 6–9.
2. Khi hủy lịch, giữ nguyên dòng dữ liệu và ghi thời điểm hủy vào `cancelled_at`. Nguồn `AGENTS.md` dòng 14 và 22.
3. Nếu giờ mới trùng với lịch khác trong cùng phòng, API trả **HTTP 409 (Conflict)**. Nguồn `AGENTS.md` dòng 15.

## 2. Kiểm tra chỗ làm lệch hoặc thiếu

Đối chiếu với [ghi chép nhóm](docs/team-notes.md) và [quy ước dự án](../starter-booking-app/AGENTS.md), cả ba câu đều đủ ý.

- Mục 2 và 7 đúng màu đỏ và mẫu ngày. [Hàm formatDate](../starter-booking-app/src/formatDate.js) cũng thêm số 0 cho ngày và tháng có một chữ số.
- Mục 5 đủ hai thao tác giữ dòng và ghi thời điểm hủy.
- Mục 12 đúng điều kiện cùng phòng, trùng giờ và mã 409.

Không cần giao lại. Lần kiểm tra này chỉ đánh giá câu trả lời về quy ước, chưa chạy thử API.
