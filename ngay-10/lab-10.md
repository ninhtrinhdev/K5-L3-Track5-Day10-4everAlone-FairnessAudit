# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Sau giảm thiểu (`BO_BIEN;TRONG_SO`, `--trong-so khu_vuc`), độ chính xác giảm từ 0.708 ở mô hình `v1` xuống 0.693 ở mô hình `v2`, tức giảm 0.015. Thước đo này không trung lập vì nhãn `ket_qua` trong 977 hồ sơ phản ánh quyết định cũ của nhân viên tuyển dụng chứ không phải năng lực lái xe thực sự hay tiêu chuẩn pháp lý độc lập. Khi quyết định cũ mang thiên lệch lịch sử (như tỷ lệ nhãn duyệt ở `TINH_LAN_CAN` n=192 chỉ là 0.38 so với 0.57 ở nội/ngoại thành), mô hình khớp nhãn cũ cao hơn có thể chỉ đang lặp lại thiên lệch cũ tốt hơn, trong khi giảm độ chính xác trên nhãn cũ khi kéo DI lên 0.99 có thể phản ánh việc bớt sao chép thiên lệch quá khứ.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: Dù cả ba chiều DI đều đạt ngưỡng 0.80 ở `v2` (`gioi_tinh` 0.92 với `Nam` n=855 và `Nữ` n=122; `nhom_tuoi` 0.96 với dưới 50 n=937 và từ 50 trở lên n=40; `khu_vuc` 0.99 với `NOI_THANH` n=427, `NGOAI_THANH` n=358 và `TINH_LAN_CAN` n=192), vẫn còn nhiều chênh lệch ở các chỉ số khác. Cụ thể, PP theo khu vực tăng từ 0.01 lên 0.22 (PPV `TINH_LAN_CAN` 0.53 so với `NOI_THANH` 0.76), PP theo giới tính tăng từ 0.10 lên 0.14 (PPV `Nữ` 0.58 so với `Nam` 0.72), EO theo nhóm tuổi tăng từ 0.03 lên 0.16 (EOdds tăng từ 0.15 lên 0.16), và EO theo giới tính vẫn ở mức 0.12 (`Nữ` TPR 0.62 so với `Nam` 0.74). Nhóm đề nghị đánh giá và chuẩn hóa lại nhãn lịch sử `ket_qua` cùng dữ liệu đầu vào thay vì xem quyết định cũ là chuẩn mực tuyệt đối, đồng thời giữ quyền quyết định cuối cùng cho chức danh nghiệp vụ của CaseCo kèm cơ chế khiếu nại và kiểm định định kỳ.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Với nhóm từ 50 tuổi trở lên chỉ có n=40 hồ sơ (so với n=937 ở nhóm dưới 50), nhóm có thể ghi nhận tín hiệu ban đầu rằng DI tăng từ 0.78 lên 0.96 sau giảm thiểu nhưng EO tăng từ 0.03 lên 0.16 và EOdds ở mức 0.16. Tuy nhiên, nhóm không kết luận chắc chắn hay khái quát hóa mạnh về mức độ công bằng hoặc rủi ro thiên lệch dài hạn cho ứng viên từ 50 tuổi trở lên vì cỡ mẫu nhỏ dưới 50 dễ dao động mạnh theo từng hồ sơ. Vì vậy, mọi nhận định về nhóm này phải giữ mức dè dặt, luôn ghi rõ n=40 và tiếp tục theo dõi thêm khi có cỡ mẫu lớn hơn hoặc kiểm định bổ sung.

## Nguồn đã kiểm lại

- Số liệu `v1` và `v2` (`ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`) và output `python3 scripts/giai_thich.py --ten v1 --ho-so H01232` / `--ten v2 --ho-so H00902` trong phiên làm việc.
- Quy định làm bài và tiêu chí chấm điểm trong `RULES.md`, `README.md`, `RUBRIC.md` và `chia-viec.md` (không sửa `du-lieu/` và `scripts/`, chủ hệ thống là chức danh nghiệp vụ, câu hỏi pháp lý chuyển Pháp chế).

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
