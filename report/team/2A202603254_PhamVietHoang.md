# Báo cáo cá nhân · Day 28

- MSSV: 2A202603254
- Họ và tên: Phạm Việt Hoàng
- Mã nhóm: PVH-2A202603254
- Vai trò: Thực hiện toàn bộ nhiệm vụ của nhóm

## Việc đã thực hiện

- T1: Khai báo thành viên và phân công nhiệm vụ trong TEAM.md.
- T2: Tái lập các chỉ số đánh giá mô hình v1 và v2, lưu tại ket-qua/metrics_repro.md.
- T3: Phân tích Recall theo class, khoảng cách, số điểm LiDAR, gap và thời gian; lưu tại ket-qua/slices.md.
- T4: Phân loại 40 episode theo bốn nguyên nhân MDL, LBL, SNS và PRC; lưu tại ket-qua/triage.json và ket-qua/sample40.json.
- T5: Thực hiện 8 thao tác sửa nhãn, lưu tại ket-qua/fixes.csv.
- T6: Tổng hợp kết quả, tính Recall có trọng số và đề xuất quyết định Hold trong report/team/group_report.md và ket-qua/decision.md.

## Kiểm chứng và điều đã học

Sử dụng evalkit để tái lập kết quả đánh giá hai phiên bản mô hình. Recall v1 đạt 83.38%, trong khi v2 đạt 79.78%. IDSW tăng từ 49 lên 94.

Kiểm tra bằng Python xác nhận triage.json có đủ 40 episode, tất cả đều có bằng chứng chứa số liệu. Kết quả phân loại gồm 22 MDL, 11 LBL, 5 SNS và 2 PRC.

Qua bài Lab, tôi hiểu rằng lỗi nhận diện và theo dõi vật thể không nhất thiết xuất phát từ mô hình mà còn có thể đến từ chất lượng nhãn, cảm biến hoặc quy trình xử lý dữ liệu. Việc phân tích nguyên nhân cần kết hợp số liệu LiDAR, diễn biến theo thời gian và thông tin tracking thay vì chỉ dựa vào độ khớp giữa hai hộp.