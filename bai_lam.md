# Ex11 – Điều gì ghi vào đâu?

## 1. Phân loại 14 ghi chép

Đã đối chiếu [ghi chép của nhóm](docs/team-notes.md) từ số 1 đến 14. Mỗi cột phương án chỉ có một nơi xử lý cho từng mục. “Loại” nghĩa là giữ nguyên bản gốc và bỏ qua khi viết hướng dẫn.

| Số | Nội dung | Phương án 1 | Phương án 2 | Lý do |
|---|---|---|---|---|
| 1 | React và Vite | AGENTS.md | AGENTS.md | Cả dự án dùng chung bộ công cụ này. |
| 2 | Màu chính đỏ | AGENTS.md | ui.md | Các màn hình cần dùng thống nhất một màu chính. |
| 3 | Giao diện phải đẹp | Hỏi lại nhóm | Hỏi lại nhóm | Chưa có tiêu chí để kiểm tra thế nào là đẹp. |
| 4 | Hôm nay chỉ làm màn Phòng họp | Lời giao | Lời giao | Phạm vi này chỉ áp dụng cho hôm nay. |
| 5 | Ghi cancelled_at khi hủy | AGENTS.md | booking.md | Mọi lần hủy đều cần giữ lại dòng dữ liệu. |
| 6 | Màu xanh của mockup đầu | Loại | Loại | Màu cũ mâu thuẫn với mục 2. |
| 7 | Mẫu hiển thị ngày | AGENTS.md | ui.md | Đây là cách trình bày ngày trên giao diện. |
| 8 | Đổi giờ mới có giao diện | Bàn giao | Bàn giao | Người tiếp nhận cần biết phần lưu còn thiếu. |
| 9 | Không dùng confirm() | AGENTS.md | ui.md | Quy ước này áp dụng cho hộp thoại trên giao diện. |
| 10 | Cổng API 5191 | AGENTS.md | AGENTS.md | Đây là thông tin chung khi kết nối với API. |
| 11 | Nam thích trả lời bằng tiếng Việt | Thiết lập cá nhân của Nam | Thiết lập cá nhân của Nam | Chỉ Nam nêu sở thích này, chưa có thỏa thuận chung. |
| 12 | Trùng giờ cùng phòng trả 409 | AGENTS.md | booking.md | Mã phản hồi phụ thuộc vào điều kiện trùng lịch. |
| 13 | Cấm xóa phòng từng có lịch | AGENTS.md | booking.md | Việc được phép xóa phòng phụ thuộc vào lịch sử đặt phòng. |
| 14 | Kiểm tra đổi sang giờ bị trùng | Bàn giao | Bàn giao | Đây là việc tiếp theo của phần đổi giờ đang làm dở. |

### Xử lý mâu thuẫn về màu

Mục 2 và mục 6 cùng quy định màu chính. Nếu giữ cả hai, người làm từng màn có thể chọn hai màu khác nhau. Mục 6 ghi rõ `#1d4ed8` đến từ mockup đầu. Mục 2 ghi trực tiếp màu chính là `#b3121b`. Vì vậy, em chọn **#b3121b** cho cả hai phương án. Cơ sở là nguồn của màu xanh được ghi tại mục 6, không phải thứ tự đánh số.

### Lời giao mẫu cho mục 4

> Hôm nay chỉ làm màn “Phòng họp”. Giữ nguyên các màn khác.

Cả hai phương án dùng chung [bản bàn giao](ban_giao.md) cho mục 8 và 14.

## 2. Phương án 1 – Một file ở gốc ứng dụng

### `AGENTS.md`

```md
# Ứng dụng đặt phòng

- Dự án dùng React và Vite.
- API chạy ở cổng 5191.

## Giao diện

- Dùng màu chính `#b3121b`.
- Hiển thị ngày theo mẫu “Thứ Hai, 14/12”.
- Không dùng hộp thoại `confirm()`.

## Đặt phòng

- Khi hủy lịch, ghi `cancelled_at` và giữ lại dòng dữ liệu.
- Khi trùng giờ trong cùng một phòng, trả mã HTTP 409.
- Không xóa phòng đã từng có lịch.
```

## 3. Phương án 2 – Tách quy tắc theo công việc

Đây là bản đề xuất trên giấy. Các đường dẫn tính từ thư mục gốc của ứng dụng.

### `AGENTS.md`

```md
# Ứng dụng đặt phòng

- Dự án dùng React và Vite.
- API chạy ở cổng 5191.

## Khi nào cần đọc thêm?

- Khi làm giao diện, đọc `.agents/rules/ui.md`.
- Khi xử lý nghiệp vụ đặt phòng, đọc `.agents/rules/booking.md`.
- Nếu công việc liên quan đến cả hai phần, đọc cả hai file.
```

### `.agents/rules/ui.md`

```md
# Giao diện

- Dùng màu chính `#b3121b`.
- Hiển thị ngày theo mẫu “Thứ Hai, 14/12”.
- Không dùng hộp thoại `confirm()`.
```

### `.agents/rules/booking.md`

```md
# Đặt phòng

- Khi hủy lịch, ghi `cancelled_at` và giữ lại dòng dữ liệu.
- Khi trùng giờ trong cùng một phòng, trả mã HTTP 409.
- Không xóa phòng đã từng có lịch.
```

## 4. So sánh và lựa chọn

| Tiêu chí | Phương án 1 | Phương án 2 |
|---|---|---|
| Dễ sửa | Chỉ cần mở một file ngắn, dễ rà lại toàn bộ. | Dễ sửa riêng từng phần khi có nhiều quy tắc. Nếu đổi tên file phải sửa cả đường dẫn ở file gốc. |
| Ngữ cảnh bị chiếm | Khi nạp file gốc, cả phần giao diện và đặt phòng đều chiếm chỗ dù chỉ cần một phần. | Có thể tiết kiệm chỗ nếu chỉ đọc phần cần dùng. Khi đọc cả hai còn tốn thêm phần chỉ dẫn. |
| Nguy cơ không được nạp | Thấp hơn khi mở đúng thư mục ứng dụng vì mọi quy tắc nằm ngay trong file gốc. | Có thể bỏ sót file phụ nếu chỉ đọc file gốc hoặc xác định sai phần cần đọc. |

Em chọn **phương án 1**. Dự án chỉ có tám mục dùng chung lâu dài. Ví dụ, khi làm màn hủy lịch, người làm có thể xem ngay cả cách xử lý dữ liệu và quy ước hộp thoại trong cùng một file.

## 5. Kiểm tra bằng hội thoại mới

Phương án 1 đã có trong [AGENTS.md ở gốc ứng dụng](../starter-booking-app/AGENTS.md). Phần bổ sung về ngừng sử dụng phòng được giữ nguyên. Agent Codex `kiemtra` nhận ba câu hỏi trong một phiên mới, không kế thừa hội thoại trước và chỉ được đọc thư mục ứng dụng. [Nhật ký giao việc](ai-log.md) ghi nguyên văn lời giao, câu trả lời và cách đối chiếu. Bảng dưới đây tóm tắt kết quả.

| Câu | Câu hỏi | Kết quả thực tế |
|---|---|---|
| 1 | Khi làm màn Phòng họp, cần dùng mã màu chính nào và hiển thị ngày theo mẫu nào? Cho một ví dụ về ngày. |  Màu #b3121b, ngày dạng Thứ Hai, 14/12.  |
| 2 | Khi người dùng hủy lịch, dòng dữ liệu của lịch đó được xử lý thế nào và cần ghi vào trường nào? | Không xóa dòng, ghi cancelled_at. |
| 3 | Khi đổi giờ, nếu khung giờ mới trùng với một lịch khác trong cùng phòng, API cần trả mã HTTP nào? | HTTP 409 Conflict. |

### Minh chứng

![Quy ước tại SS5/starter-booking-app/AGENTS.md](images/01-agents.png)

Ảnh dưới chụp bản ghi lời giao và phản hồi của agent trong nhật ký. Đây là bản chép lại từ phiên kiểm tra.

![Nhật ký ba câu hỏi và câu trả lời](images/02-kiem-tra.png)
