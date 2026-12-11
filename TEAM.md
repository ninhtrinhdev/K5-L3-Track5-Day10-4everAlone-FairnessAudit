# TEAM · Track 5 · Day 10

- **Tên nhóm** 4everAlone
- **Lớp** K5 · L3 · Track 5
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | hoangngochieu10012000 | | | TV1 · Trưởng kỹ thuật: Người chạy 3 chu trình; Lab 10 Phần A bước 1–3 (`v1`, `v2`, `dac-trung-v2.txt`, `kiem-dinh.md` mục 1–3); Phần B mục 0 (1 vai), mục 1 (giao thoa), mục 2 (Rashomon); cung cấp số từ `ket-qua/` cho model card |
| 2 | Danh1126 | | | TV2 · Chu trình 3 và Lab 10: Chu trình 3 (`thu-tu-choi.md`); Lab 10 Phần A bước 4–6 (`kiem-dinh.md` mục 4–5, `lab-10.md`); Phần B mục 3 (khiếu nại), mục 4 (thiếu nhân khẩu), mục 6 (kiểm định LLM); mục "Quản trị AI", "Tuân thủ pháp luật về AI", "Bộ máy quản trị AI", "Công bằng và minh bạch của mô hình" trong `capstone/van-hanh/charter-v0.md` |
| 3 | ZuyNoNguyen | | | TV3 · Checkpoint 2: Chu trình 1 (`bien-dai-dien.csv`); Lab 10 Phần A hỗ trợ đối chiếu số; Phần B mục 0 (1 vai Pháp chế); Chính: `model-card.md` (10 mục + bản cho ứng viên), `checkpoint-2.md`, chép file Ngày 9 và DPIA Ngày 6, soát chéo A10 |
| 4 | ninhtrinhdev | | | TV4 · Chu trình 2 · Đo công bằng: tính tay trên 20 ứng viên (`tinh-tay.md`), chạy `kiem_tinh_tay.py` và `labkit` để soát lại; đẩy bài lên `main` |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | ZuyNoNguyen | | hoangngochieu10012000 |
| Chu trình 2 · Đo công bằng | ninhtrinhdev | | hoangngochieu10012000 |
| Chu trình 3 · Thư từ chối | Danh1126 | | hoangngochieu10012000 |
| Lab 10 | Danh1126 | | hoangngochieu10012000 |
| Checkpoint 2 · người trình bày nếu được gọi | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hoangngochieu10012000

- Việc đã làm: Chạy kiểm tra môi trường (`check_setup.py`), huấn luyện và đo công bằng mô hình gốc `v1` (`ket-qua/v1-*`); chọn chỉ số chính `DI` (ngưỡng `0.80`) trước khi giảm thiểu và điền mục 1–3 `ngay-10/kiem-dinh.md`; tinh chỉnh `ngay-10/dac-trung-v2.txt` (bỏ 5 biến nhạy cảm/đại diện, giữ 4 đặc trưng liên quan trực tiếp công việc) kết hợp cân lại trọng số `--trong-so khu_vuc` để tạo `v2` (`ket-qua/v2-*`); chạy và điền mục 0 (1 vai), mục 1 (giao thoa `v1`/`v2`) và mục 2 (Rashomon) trong `ngay-10/lab-10-phan-b/tra-loi.md`.
- Điều học được: Bỏ cột nhạy cảm hay biến đại diện có thể kéo DI trên từng chiều đơn lẻ qua ngưỡng 0.80 (khu vực từ 0.47 lên 0.99, tuổi 0.78 lên 0.96, giới tính 0.85 lên 0.92), nhưng luôn đi kèm đánh đổi (độ chính xác giảm từ 0.708 xuống 0.693, PP khu vực tăng từ 0.01 lên 0.22, EO nhóm tuổi nhỏ n=40 tăng từ 0.03 lên 0.16) và phân tích giao thoa vẫn phát hiện ô thấp hơn 0.80 (`Nữ × NOI_THANH`, IR = 0.72) cùng 115/977 hồ sơ có thể bị lật quyết định trong tập Rashomon.

### @ZuyNoNguyen

- Việc đã làm: Hoàn thiện `ngay-10/bien-dai-dien.csv` (phân loại 10 đặc trưng `F01`–`F10` theo Cramér's V và mức liên quan công việc); điền vai `Pháp chế` (`DI`) trong mục 0 của `ngay-10/lab-10-phan-b/tra-loi.md`; viết đầy đủ 10 mục `capstone/khung-ai/model-card.md` cho DriverFast v2 (kèm bản tóm tắt bằng lời thường cho ứng viên); chép `so-dang-ky-ai.csv`, `chinh-sach-ai.md`, `danh-gia-tac-dong.md` từ Ngày 9 và `dpia-ngay-6.md` từ Ngày 6 sang `capstone/khung-ai/`; soát chéo `A10` và hoàn thiện `capstone/checkpoint-2.md`.
- Điều học được: Dù loại bỏ các biến nhạy cảm và biến đại diện để đưa DI cả 3 chiều đơn lẻ lên `>= 0.80`, việc kiểm định sâu hơn (PP, EO nhóm nhỏ, phân tích giao thoa và tập Rashomon) vẫn rất cần thiết, đồng thời mọi thông tin quản trị như chủ hệ thống (`Trưởng phòng Tuyển dụng tài xế`), mức rủi ro và chỉ số công bằng phải thống nhất xuyên suốt từ danh mục, sổ đăng ký, AIIA đến model card.

### @Danh1126

- Việc đã làm: Viết thư từ chối H01232 (`thu-tu-choi.md`) và dòng cho Ủy ban về lý do thật là khu vực sống (`TINH_LAN_CAN`, -0.84); điền `kiem-dinh.md` mục 4–5 (giải thích hồ sơ H00902, đề xuất `DUYET_CO_DIEU_KIEN` với ba điều kiện) và ba câu trong `ngay-10/lab-10.md`; điền Phần B mục 3 (khiếu nại), mục 4 (thiếu nhân khẩu học, cận DI 0.82 đến 0.99) và mục 6 (kiểm định LLM lọc CV, 40 CV) trong `ngay-10/lab-10-phan-b/tra-loi.md`; viết bốn mục Ngày 7–10 trong `capstone/van-hanh/charter-v0.md`.
- Điều học được: Lý do thật kéo điểm xuống mạnh nhất của H01232 là khu vực sống (-0.84), và đó là lý do không viết được vào thư từ chối gửi ứng viên; lý do không viết được vào thư là dấu hiệu đặc trưng không nên dùng. Ở v2 nhóm `TINH_LAN_CAN` vẫn phải thêm trung bình 9.98 điểm khi khiếu nại dù v2 đã bỏ cột khu vực (v1 là 13.42), vì biến đại diện còn nằm trong các đặc trưng khác. Khi kiểm định LLM, số CV bị lật khi đổi tên (2) bằng số CV bị lật khi chỉ gọi lại (2), nên phải đo nhiễu của chính mô hình trước khi kết luận có thiên lệch.

### @ninhtrinhdev

- Việc đã làm: Tính tay Chu trình 2 trên 20 ứng viên và điền `ngay-10/tinh-tay.md`: tỷ lệ duyệt Nam 0.50 và Nữ 0.50, TPR Nam 1.00 (5/5) và Nữ 0.63 (5/8); chạy `scripts/kiem_tinh_tay.py` và `python -m labkit` cho đến khi in "Sẵn sàng nộp"; đẩy bài lên `main` của fork.
- Điều học được: Hai nhóm có tỷ lệ duyệt bằng nhau (0.50 và 0.50) vẫn có thể bất công về cơ hội: 3 nữ đủ điều kiện (U16, U17, U18) bị từ chối trong khi không nam đủ điều kiện nào bị từ chối. Vì vậy phải chọn thước đo theo quyết định cần bảo vệ trước khi nhìn số, và không dùng tỷ lệ duyệt một mình để kết luận mô hình công bằng.
