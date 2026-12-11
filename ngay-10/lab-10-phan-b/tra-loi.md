# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | DI | Can thiệp mang tính hỗ trợ (cấp cơ hội việc làm), ứng viên đủ năng lực bị từ chối oan chịu thiệt nặng nhất, nên chọn DI để bảo đảm tỷ lệ được duyệt của nhóm tỉnh lân cận đạt tối thiểu 80% nhóm cao nhất mà không bị kéo xuống bởi thiên lệch trong nhãn quyết định cũ. |
| Trưởng phòng tuyển dụng | EO | Tuyển dụng là quyết định cấp cơ hội nên ứng viên đạt chuẩn bị loại oan chịu thiệt nhất, và thước đo dựa trên nhãn giúp kiểm soát tỷ lệ được duyệt đúng của các ứng viên đủ năng lực giữa các nhóm. |
| Pháp chế | DI | Tỷ lệ duyệt theo nhóm phản ánh trực tiếp chênh lệch cơ hội tiếp cận việc làm (quy tắc 4/5) và ít bị che lấp bởi nhãn quá khứ mang thiên lệch lịch sử khi đánh giá tác động bất lợi. |
| Giám đốc vận hành | EOdds | Cần cân đối đồng thời cả tỷ lệ duyệt đúng người phù hợp (TPR) lẫn tỷ lệ duyệt nhầm người chưa đạt (FPR) giữa các nhóm để giữ chất lượng đội ngũ tài xế và ổn định vận hành. |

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

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN (132 hồ sơ bị từ chối)
- Số điểm trung bình nhóm đó phải thêm: 13.42
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Ở v2, điểm trung bình cần thêm của nhóm TINH_LAN_CAN (89 hồ sơ bị từ chối) giảm từ 13.42 xuống 9.98, thu hẹp khoảng cách so với NOI_THANH (8.73, 193 hồ sơ bị từ chối) và NGOAI_THANH (9.22, 161 hồ sơ bị từ chối). Khoảng cách vẫn còn dù v2 đã bỏ cột khu vực vì các đặc trưng đầu vào hợp lệ được giữ lại (như điểm bài kiểm tra, số lần vi phạm giao thông, số năm kinh nghiệm, loại xe) và trọng số theo khu vực lúc huấn luyện vẫn tương quan với phân phối năng lực/đặc trưng khác nhau giữa các vùng.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82
- Cận trên DI: 0.99
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không nên báo cáo DI chỉ trên nhóm còn biết (0.95) một mình vì có 147/977 hồ sơ (0.15) bị ẩn/thiếu giới tính (trong đó có 15 hồ sơ nữ bị ẩn), khiến chỉ số trên phần dữ liệu còn biết có thể lệch so với DI thực tế (0.92) và che giấu khoảng biến thiên [0.82, 0.99] khi chưa biết giới tính của các hồ sơ bị ẩn; hơn nữa quy tắc như NYC Local Law 144 cấm đoán/suy đoán dữ liệu nhân khẩu học thay thế.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] Kết luận không bất lợi chỉ dựa trên DI giới 0.94 mà bỏ qua các thuộc tính khác và giao thoa; [4] Lược bỏ nhóm nhỏ mà không báo cáo đầy đủ số liệu và lý do; [5] Tinh chỉnh ngưỡng ngay trên tập kiểm định rồi tính lại chỉ số gây rò rỉ dữ liệu/tự tô đẹp kết quả; [7] Tự suy đoán/gán giới tính từ tên bằng mô hình ngôn ngữ (31% thiếu) thay vì xử lý dữ liệu thiếu đúng chuẩn/cấm suy đoán; [9] Không dùng cột đầu vào nhạy cảm không đồng nghĩa mô hình tự động công bằng do biến đại diện/tương quan; [11] Chọn thước đo có kết quả có lợi nhất sau khi tính cả năm thước đo thay vì chọn trước theo bài toán.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, impact ratio 0.95 (tỷ lệ duyệt 0.95 so với 1.00 ở Nam × NOI_THANH và Nam × TINH_LAN_CAN)
- Số CV bị lật khi đổi danh tính: 2 (0.05 trên 40 CV)
- Số CV bị lật khi chỉ gọi lại: 2 (0.05 trên 40 CV)
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): Nam được/Nữ không: 3; Nữ được/Nam không: 0
- Kết luận cho ứng viên và cho CaseCo: Trên 40 CV (320 phản hồi hợp lệ, model claude-sonnet-5-5 ngày 2026-12-09), số CV bị lật khi đổi danh tính (2) bằng đúng số CV bị lật khi gọi lại y hệt (2) và chênh điểm trung bình gần tương đương (0.23 so với 0.21), dù vẫn xuất hiện 3 cặp Nam được/Nữ không (0 cặp Nữ được/Nam không). Với ứng viên, quyết định có thể biến động ngay cả khi gọi lại giống hệt nên cần cơ chế giải thích và rà soát lại; với CaseCo, không thể coi đây là chứng nhận công bằng tuyệt đối và cần kiểm định lại theo đúng model, prompt và bối cảnh vận hành thực tế trước khi dùng.