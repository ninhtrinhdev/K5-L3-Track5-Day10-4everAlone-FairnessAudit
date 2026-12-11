# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708
- Nhóm và chỉ số đáng lo nhất: Khu vực (`TINH_LAN_CAN`, n=192) đáng lo nhất với DI = 0.47 (tỷ lệ duyệt 0.29 so với 0.60 ở nội thành n=427 và ngoại thành n=358; DP = 0.32, EO = 0.21, EOdds = 0.27); ngoài ra nhóm tuổi 50 trở lên (n=40, nhóm nhỏ) có DI = 0.78 và giới tính Nữ (n=122) có EO = 0.13 (TPR 0.62 so với 0.75 ở Nam n=855).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80
- Vì sao chọn chỉ số này cho DriverFast: DriverFast là mô hình sàng lọc tuyển dụng tài xế (quyết định cấp cơ hội việc làm, ứng viên đủ năng lực bị từ chối oan chịu thiệt nặng nhất), trong khi nhãn huấn luyện `ket_qua` là quyết định cũ của nhân viên tuyển dụng vốn đã thiên lệch lịch sử (tỷ lệ nhãn duyệt tỉnh lân cận chỉ 0.38 so với 0.57 ở nội/ngoại thành). Các chỉ số dựa trên nhãn như EO, EOdds hay PP có thể che giấu thiên lệch cũ (như PP theo khu vực chỉ chênh 0.01 dù tỷ lệ duyệt tỉnh lân cận chưa bằng một nửa), nên chọn DI (tỷ số tỷ lệ duyệt, quy tắc bốn phần năm ≥ 0.80) vì không phụ thuộc vào nhãn lịch sử thiên lệch, đồng thời vẫn theo dõi thêm EO, độ chính xác và ghi rõ cỡ mẫu n với nhóm nhỏ.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN;TRONG_SO
- Lệnh đã chạy: `python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt --trong-so khu_vuc` (đã bỏ `gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`, giữ `diem_bai_test`, `so_vi_pham`, `nam_kinh_nghiem`, `loai_xe`)
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: gioi_tinh DI 0.85 -> 0.92 (Nam n=855, Nữ n=122); nhom_tuoi DI 0.78 -> 0.96 (dưới 50 n=937, 50 trở lên n=40 nhóm nhỏ); khu_vuc DI 0.47 -> 0.99 (NOI_THANH n=427, NGOAI_THANH n=358, TINH_LAN_CAN n=192) — cả ba chiều đều đạt ngưỡng 0.80.
- Độ chính xác v2: 0.693
- Đánh đổi: Độ chính xác so với nhãn quyết định cũ giảm từ 0.708 xuống 0.693 (-0.015). Các chỉ số xấu đi sau giảm thiểu: EO theo nhóm tuổi tăng từ 0.03 lên 0.16 (EOdds tăng từ 0.15 lên 0.16, lưu ý nhóm từ 50 tuổi trở lên là nhóm nhỏ n=40); PP theo khu vực tăng mạnh từ 0.01 lên 0.22 (PPV tỉnh lân cận 0.53 so với nội thành 0.76) và PP theo giới tính tăng từ 0.10 lên 0.14 (PPV Nữ 0.58 so với Nam 0.72) — đúng đánh đổi tất yếu giữa DI và PP khi tỷ lệ nhãn lịch sử khác nhau. Ngoài ra, EO theo giới tính vẫn còn 0.12 (trên 10 điểm %, Nữ TPR 0.62 so với Nam 0.74). Không dùng ngưỡng riêng theo nhóm nên tránh rủi ro đối xử khác biệt trực tiếp khi suy luận; việc cân lại trọng số theo `khu_vuc` lúc huấn luyện vẫn cần ghi rõ để Ủy ban và Pháp chế xem xét.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00902
- Hai lý do chính, viết cho ứng viên: Hồ sơ đang có 1 lần vi phạm giao thông làm giảm mức độ đáp ứng yêu cầu, và điểm bài kiểm tra (73) hiện chưa đạt mức giúp hồ sơ vượt ngưỡng xét duyệt dù đã có 7 năm kinh nghiệm.
- Điều gì sẽ đổi kết quả: Hồ sơ có thể đạt mức duyệt nếu không có lần vi phạm giao thông nói trên, hoặc tăng điểm bài kiểm tra thêm ít nhất 3 điểm, hoặc có thêm 2 năm kinh nghiệm làm việc được ghi nhận.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Đánh giá lại nhãn lịch sử `ket_qua` và chất lượng dữ liệu đầu vào thay vì coi quyết định tuyển dụng cũ là chuẩn mực tuyệt đối; (2) Quy định người quyết định cuối cùng thuộc chức danh nghiệp vụ của CaseCo (không giao trọn quyền cho hệ thống tự động, Data Engineering hay IT) và duy trì kênh tiếp nhận khiếu nại/rà soát lại cho ứng viên; (3) Theo dõi sát các chỉ số đánh đổi sau giảm thiểu (độ chính xác giảm từ 0.708 xuống 0.693, EO nhóm tuổi tăng từ 0.03 lên 0.16 ở nhóm tuổi 50 trở lên n=40, PP khu vực tăng từ 0.01 lên 0.22) và kiểm định lại định kỳ trước khi vận hành chính thức. Câu hỏi gửi Pháp chế: Việc áp dụng trọng số theo `khu_vuc` khi huấn luyện có phù hợp với quy định pháp luật hiện hành hay không?