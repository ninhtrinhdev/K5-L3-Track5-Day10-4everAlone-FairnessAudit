# TEAM · Track 5 · Day 10

- **Tên nhóm**
- **Lớp**
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | hoangngochieu10012000 | | | TV1 · Trưởng kỹ thuật: Người chạy 3 chu trình; Lab 10 Phần A bước 1–3 (`v1`, `v2`, `dac-trung-v2.txt`, `kiem-dinh.md` mục 1–3); Phần B mục 0 (1 vai), mục 1 (giao thoa), mục 2 (Rashomon); cung cấp số từ `ket-qua/` cho model card |
| 2 | | | | |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | | | hoangngochieu10012000 |
| Chu trình 2 · Đo công bằng | | | hoangngochieu10012000 |
| Chu trình 3 · Thư từ chối | | | hoangngochieu10012000 |
| Lab 10 | | | hoangngochieu10012000 |
| Checkpoint 2 · người trình bày nếu được gọi | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hoangngochieu10012000

- Việc đã làm: Chạy kiểm tra môi trường (`check_setup.py`), huấn luyện và đo công bằng mô hình gốc `v1` (`ket-qua/v1-*`); chọn chỉ số chính `DI` (ngưỡng `0.80`) trước khi giảm thiểu và điền mục 1–3 `ngay-10/kiem-dinh.md`; tinh chỉnh `ngay-10/dac-trung-v2.txt` (bỏ 5 biến nhạy cảm/đại diện, giữ 4 đặc trưng liên quan trực tiếp công việc) kết hợp cân lại trọng số `--trong-so khu_vuc` để tạo `v2` (`ket-qua/v2-*`); chạy và điền mục 0 (1 vai), mục 1 (giao thoa `v1`/`v2`) và mục 2 (Rashomon) trong `ngay-10/lab-10-phan-b/tra-loi.md`.
- Điều học được: Bỏ cột nhạy cảm hay biến đại diện có thể kéo DI trên từng chiều đơn lẻ qua ngưỡng 0.80 (khu vực từ 0.47 lên 0.99, tuổi 0.78 lên 0.96, giới tính 0.85 lên 0.92), nhưng luôn đi kèm đánh đổi (độ chính xác giảm từ 0.708 xuống 0.693, PP khu vực tăng từ 0.01 lên 0.22, EO nhóm tuổi nhỏ n=40 tăng từ 0.03 lên 0.16) và phân tích giao thoa vẫn phát hiện ô thấp hơn 0.80 (`Nữ × NOI_THANH`, IR = 0.72) cùng 115/977 hồ sơ có thể bị lật quyết định trong tập Rashomon.

### @ten-github

- Việc đã làm:
- Điều học được:
