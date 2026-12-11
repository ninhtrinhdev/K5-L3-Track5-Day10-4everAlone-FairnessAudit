# Checkpoint 2 · Khung quản trị AI v1 · Nhóm 4everAlone

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Đã phân loại đủ 11 hệ thống (7 hệ thống AI, 4 hệ thống không phải AI) với chủ hệ thống là chức danh nghiệp vụ rõ ràng. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Đã xếp loại rủi ro theo EU AI Act và khung Việt Nam kèm căn cứ pháp lý và nghĩa vụ tuân thủ cho cả 7 hệ thống AI. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Đã chép đầy đủ sổ đăng ký AI (A01–A15) và bản phác thảo chính sách AI (9 mục, gồm 3 hành vi cấm CM1–CM3) từ Ngày 9. |
| DPIA (Ngày 6) | capstone/khung-ai/dpia-ngay-6.md | Đã chép bản DPIA Ngày 6 (FaceCheck và SafeScore, kết luận DUNG triển khai v0.9) sang để làm tài liệu đối chiếu. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Đã chép đầy đủ đánh giá tác động AIIA cho A10 DriverFast từ fork Ngày 9, phân tích rõ tác hại, quyền lợi và biện pháp kiểm soát. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | Đã hoàn thành phần kiểm định kỹ thuật v1, chọn chỉ số DI >= 0.80 và giảm thiểu v2 (mục 1–3); đang hoàn thiện phần giải thích và đề xuất Ủy ban (mục 4–5). |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Đã hoàn thiện đủ 10 mục theo Mitchell et al. (2019) khớp số liệu `ket-qua/v2-*` và có bản tóm tắt bằng lời thường cho ứng viên. |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | Mức tác động CAO | EU: CAO; VN: THAP | EU: CAO; VN: THAP; Nội bộ: CAP_3 | CAP_3 (Rủi ro cao còn lại) | Tham chiếu rủi ro cao (sàng lọc tuyển dụng) | CO |
| Tác hại hay chỉ số công bằng chính | Quyết định HO_TRO | EU Phụ lục III 4(a) | Quy tắc R3a;R3b | Từ chối nhầm, chênh lệch duyệt (<0.80), thiếu giải thích | DI >= 0.80 (theo dõi EO, EOdds, PP) | CO |

## Điểm yếu nhất nhóm tự thấy

- Về mặt kỹ thuật (DriverFast v2): sau khi giảm thiểu để DI đạt >= 0.80 trên cả 3 chiều đơn lẻ, độ chính xác giảm từ 0.708 xuống 0.693, PP theo khu vực tăng từ 0.01 lên 0.22, EO nhóm tuổi nhỏ (50 trở lên, n=40) tăng lên 0.16, và phân tích giao thoa vẫn còn ô `Nữ × NOI_THANH` có impact ratio 0.72 (dù khoảng tin cậy chứa 0.80).
- Về mặt hồ sơ quản trị: cần hoàn thiện nốt mục 4–5 của `ngay-10/kiem-dinh.md` (giải thích và đề xuất Ủy ban) và rà soát đồng bộ toàn bộ trước khi chạy `python3 -m labkit --checkpoint-2` để nộp bài.
