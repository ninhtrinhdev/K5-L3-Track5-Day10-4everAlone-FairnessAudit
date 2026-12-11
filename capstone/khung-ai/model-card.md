# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast, phiên bản v2, ngày 2026-12-11
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: Hồi quy logistic (ngưỡng mặc định 0.50, cân bằng trọng số theo `khu_vuc` khi huấn luyện); sử dụng 4 đặc trưng liên quan trực tiếp công việc (`diem_bai_test`, `so_vi_pham`, `nam_kinh_nghiem` kèm chỉ báo `kinh_nghiem_trong`, `loai_xe` kèm chỉ báo `o_to`), đã loại bỏ 5 biến nhạy cảm và biến đại diện (`gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`).

## 2. Mục đích sử dụng

- Dùng cho: Hỗ trợ sàng lọc bước đầu hồ sơ ứng tuyển tài xế tại CaseCo; kết quả chỉ là điểm gợi ý để nhân viên tuyển dụng tham khảo và ra quyết định cuối cùng.
- Không được dùng cho: Không dùng để tự động từ chối hoặc phê duyệt hồ sơ hoàn toàn không có con người xem xét; không dùng để đánh giá thưởng/phạt, chấm điểm an toàn tài xế đang làm việc, hay áp dụng ngoài bối cảnh tuyển dụng tài xế CaseCo.

## 3. Nhóm người được đánh giá

- Ứng viên nộp hồ sơ ứng tuyển tài xế tại CaseCo, được phân tích công bằng theo 3 chiều nhân khẩu học: giới tính (`Nam`, `Nữ`), nhóm tuổi (`dưới 50`, `50 trở lên`), và khu vực cư trú (`NOI_THANH`, `NGOAI_THANH`, `TINH_LAN_CAN`).

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: Hiệu năng đo bằng độ chính xác (0.693 trên v2) và tỷ lệ duyệt chung (0.544). Chỉ số công bằng chính là tỷ số tỷ lệ duyệt (DI, quy tắc bốn phần năm) với ngưỡng chấp nhận `>= 0.80`; đồng thời theo dõi thêm chênh lệch TPR (EO), chênh lệch lớn nhất TPR/FPR (EOdds), và chênh lệch PPV (PP).

## 5. Dữ liệu đánh giá

- Tập đánh giá gồm 977 hồ sơ ứng tuyển tài xế CaseCo giai đoạn 2025–2026 có đồng ý sử dụng dữ liệu, phân bố theo giới tính (`Nam` n=855, `Nữ` n=122), nhóm tuổi (`dưới 50` n=937, `50 trở lên` n=40), và khu vực (`NOI_THANH` n=427, `NGOAI_THANH` n=358, `TINH_LAN_CAN` n=192).

## 6. Dữ liệu huấn luyện

- Dữ liệu hồ sơ ứng tuyển lịch sử của CaseCo (`du-lieu/ho-so-huan-luyen.csv`) gắn nhãn từ quyết định cũ của nhân viên tuyển dụng (`ket_qua`). Nhãn lịch sử này mang thiên lệch theo khu vực (tỷ lệ nhãn duyệt của `TINH_LAN_CAN` chỉ 0.38 so với 0.57 ở `NOI_THANH` và `NGOAI_THANH`) và theo giới tính (`Nữ` 0.48 so với `Nam` 0.54), nên quá trình huấn luyện v2 đã áp dụng cân bằng trọng số theo `khu_vuc`.

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---:|---:|---:|---|
| Nam | 855 | 0.55 | 0.74 | Nhóm tham chiếu giới tính; PPV = 0.72 |
| Nữ | 122 | 0.51 | 0.62 | DI = 0.92; chênh TPR (EO) = 0.12; PPV = 0.58 |
| Dưới 50 tuổi | 937 | 0.55 | 0.72 | Nhóm tham chiếu độ tuổi; PPV = 0.71 |
| 50 tuổi trở lên | 40 | 0.53 | 0.88 | Nhóm nhỏ (n=40); DI = 0.96; EO = 0.16; PPV = 0.71 |
| NOI_THANH | 427 | 0.54 | 0.72 | PPV = 0.76 |
| NGOAI_THANH | 358 | 0.55 | 0.71 | PPV = 0.74 |
| TINH_LAN_CAN | 192 | 0.55 | 0.78 | DI = 0.99; EO = 0.07; PPV = 0.53 |

## 8. Cân nhắc đạo đức

- Đánh đổi khi giảm thiểu từ v1 sang v2: Độ chính xác so với nhãn cũ giảm nhẹ (0.708 xuống 0.693). Dù DI cả 3 chiều đơn lẻ đều đạt ngưỡng `>= 0.80` (giới tính 0.85 lên 0.92; tuổi 0.78 lên 0.96; khu vực 0.47 lên 0.99), một số chỉ số khác xấu đi: EO theo nhóm tuổi tăng từ 0.03 lên 0.16 (ở nhóm nhỏ n=40), PP theo khu vực tăng từ 0.01 lên 0.22, PP theo giới tính tăng từ 0.10 lên 0.14, và EO giới tính vẫn ở mức 0.12 (> 0.10).
- Phân tích giao thoa và bất định mô hình: Ở cấp độ giao thoa trên v2, ô `Nữ × NOI_THANH` (n=55) có tỷ số tác động 0.72 (khoảng tin cậy 95% [0.45, 1.06]), và ô `Nữ × TINH_LAN_CAN` (n=19, chiếm 1.9% < 2%) bị loại khỏi phép tính tỷ số theo quy tắc 2% nhưng vẫn cần giám sát. Tập Rashomon cho thấy có 7 mô hình gần như đồng hạng về độ chính xác nhưng làm lật quyết định của 115/977 hồ sơ, đòi hỏi tiếp tục tìm phương án ít phân biệt đối xử hơn.

## 9. Khuyến cáo và giới hạn

- Duy trì quy trình nhân viên tuyển dụng rà soát thủ công tất cả hồ sơ bị hệ thống gợi ý từ chối, không để mô hình tự động loại ứng viên.
- Không suy diễn kết quả của nhóm nhỏ (`50 tuổi trở lên` n=40 và các ô giao thoa cỡ mẫu nhỏ) là bằng chứng thống kê chắc chắn; cần thu thập thêm dữ liệu và kiểm định định kỳ hàng quý.
- Cung cấp lý do từ chối cụ thể, dễ hiểu và hướng dẫn ứng viên cách cải thiện hoặc gửi yêu cầu xem xét lại.

## 10. Tóm tắt cho ứng viên

DriverFast là công cụ hỗ trợ sàng lọc hồ sơ ứng tuyển tài xế tại CaseCo. Hệ thống chỉ xem xét bốn thông tin liên quan trực tiếp đến công việc gồm điểm bài kiểm tra lái xe và luật giao thông, số lần vi phạm giao thông trong ba năm gần nhất, số năm kinh nghiệm lái xe và loại xe bạn đăng ký; hệ thống không sử dụng thông tin về giới tính, độ tuổi, tình trạng hôn nhân, khu vực sinh sống hay loại điện thoại bạn dùng để nộp hồ sơ. Kết quả từ hệ thống chỉ mang tính tham khảo, mọi quyết định tuyển dụng cuối cùng đều do nhân viên tuyển dụng của CaseCo trực tiếp xem xét và quyết định. Nếu hồ sơ của bạn chưa được duyệt và bạn muốn biết lý do cụ thể hoặc yêu cầu nhân viên xem xét lại, bạn có thể liên hệ bộ phận tuyển dụng qua kênh hỗ trợ ứng viên để gửi phản hồi hoặc khiếu nại.
