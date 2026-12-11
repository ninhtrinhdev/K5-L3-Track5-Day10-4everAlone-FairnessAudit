# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | DI | Can thiệp mang tính hỗ trợ (cấp cơ hội việc làm), ứng viên đủ năng lực bị từ chối oan chịu thiệt nặng nhất, nên chọn DI để bảo đảm tỷ lệ được duyệt của nhóm tỉnh lân cận đạt tối thiểu 80% nhóm cao nhất mà không bị kéo xuống bởi thiên lệch trong nhãn quyết định cũ. |
| Trưởng phòng tuyển dụng | … | … |
| Pháp chế | DI | Can thiệp tuyển dụng mang tính hỗ trợ (cấp cơ hội việc làm) nên chọn DI (ngưỡng 0.80) để giảm rủi ro phân biệt đối xử gián tiếp và tránh phụ thuộc nhãn lịch sử thiên lệch, đồng thời theo dõi thêm EO và lưu hồ sơ giải trình. |
| Giám đốc vận hành | … | … |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n=55, 5.6% hồ sơ, tỷ lệ duyệt 0.42 so với ô chuẩn Nữ × NGOAI_THANH có tỷ lệ duyệt 0.58)
- Impact ratio ô đó: 0.72
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN (n=19, chiếm 1.9% hồ sơ < 2% theo quy tắc NYC Local Law 144 nên bị loại khỏi phép tính tỷ số nhưng phải ghi rõ lý do và số liệu; tỷ lệ duyệt của ô ở v1 là 0.32, ở v2 là 0.58)
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ để kết luận chắc chắn có bất lợi, vì khoảng tin cậy 95% của Nữ × NOI_THANH là [0.45, 1.06], chứa ngưỡng 0.80 (cỡ mẫu n=55 và ô chuẩn Nữ × NGOAI_THANH chỉ có n=48); tuy nhiên điều này không đồng nghĩa với "đạt" mà là chưa đủ bằng chứng thống kê, cần thu thập thêm dữ liệu và theo dõi tiếp.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7 (trên 20 mô hình bootstrap, ε = 0.01 quanh độ chính xác tốt nhất 0.713)
- Số hồ sơ bị lật: 115 (115/977 hồ sơ, chiếm 11.8%)
- Dải DI giới trong tập: 0.92 đến 1.00 (DI khu vực trong tập từ 0.96 đến 0.98)
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Lập luận này không đứng vững (nguyên tắc less discriminatory alternative): trong tập Rashomon có 7 mô hình gần như cùng độ chính xác (chênh không quá 1 điểm %, 0.704–0.713) nhưng DI giới dao động từ 0.92 đến 1.00 và DI khu vực từ 0.96 đến 0.98 (ví dụ hạt 15 và 20 đạt độ chính xác 0.704 với DI giới 1.00, DI khu vực 0.98), đồng thời 115 hồ sơ bị lật quyết định tùy mô hình; vì vậy công ty phải chủ động tìm kiếm phương án thay thế ít phân biệt đối xử hơn thay vì khẳng định mô hình tốt nhất buộc phải chấp nhận chênh lệch đó.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: …
- Số điểm trung bình nhóm đó phải thêm: …
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: …

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: …
- Cận trên DI: …
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: …

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): …
- Lý do ngắn cho từng đoạn: …

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: …
- Số CV bị lật khi đổi danh tính: …
- Số CV bị lật khi chỉ gọi lại: …
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): …
- Kết luận cho ứng viên và cho CaseCo: …
