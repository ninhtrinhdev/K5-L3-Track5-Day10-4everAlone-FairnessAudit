# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có. Nam và Nữ cùng được duyệt 5/10, tỷ lệ 0.50 cho cả hai nhóm, DI = 1.00.
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không. Nam đủ điều kiện được duyệt 5/5 (TPR 1.00), Nữ đủ điều kiện chỉ được duyệt 5/8 (TPR 0.63), nên 3 nữ đủ điều kiện (U16, U17, U18) bị từ chối oan trong khi không có nam đủ điều kiện nào bị từ chối.
