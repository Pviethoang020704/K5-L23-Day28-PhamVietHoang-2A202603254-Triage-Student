# Báo cáo gửi đội mô hình — Nhóm PVH-2A202603254

## Kết luận ngắn (2 câu)

Mô hình v2 suy giảm Recall, Precision và độ ổn định theo dõi so với v1, đặc biệt ở class 5. Đề xuất Hold v2 để kiểm chứng các nguyên nhân và cải thiện khả năng nhận diện, theo dõi vật thể trước khi phát hành.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83.38% (5683/6816), v2 = 79.78% (5438/6816). Chênh lệch = -3.59 điểm phần trăm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | ---: | ---: |
| MDL | 22 | 40 |
| LBL | 11 | 40 |
| SNS | 5 | 40 |
| PRC | 2 | 40 |

MDL chiếm 55%, LBL chiếm 27.5%, SNS chiếm 12.5% và PRC chiếm 5% trong mẫu phân loại.

Do mẫu ưu tiên một số loại lỗi và chưa thực hiện đối chiếu nguyên nhân trên cùng hộp và frame giữa hai phiên bản, chưa đủ chứng cứ để quy phần chênh lệch Recall cho từng nguyên nhân.

## Căn cứ sửa nhãn

Đã thực hiện 8 thao tác delete_label trong fixes.csv, tương ứng 8/30 thao tác cho phép.

- Căn cứ từng thao tác: xóa do nhãn ở vị trí không có điểm nào
- Những lỗi vị trí nhãn không được hỗ trợ bởi công cụ sửa cần chuyển cho đội phụ trách nhãn kiểm tra.
- Chất lượng nhãn khôi phục: chưa có kết quả từ Coach.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL | 22/40 episode; Recall class 5 giảm từ 84.48% xuống 44.25%; IDSW tăng từ 49 lên 94 | Kiểm tra khả năng nhận diện class 5 và thuật toán tracking | P1 |
| 2 | LBL | 11/40 episode được phân loại LBL; thực hiện 8 thao tác sửa nhãn | Rà soát chất lượng nhãn, ID và vị trí hộp | P2 |
| 3 | SNS | 5/40 episode; Recall nhóm dưới 8 điểm LiDAR của v2 chỉ đạt 8.00% | Kiểm tra vật thể có mật độ điểm thấp và khả năng nhận diện ở xa | P3 |
| 4 | PRC | 2/40 episode; có 45 frame gần gap xuất hiện từ hai track bị bỏ sót trở lên ở v2 | Kiểm tra đồng bộ dữ liệu và xử lý ego-motion quanh gap | P4 |

## Recall có trọng số theo class

Chọn trọng số 1 cho class 1, 2, 3 và trọng số 2 cho class 4, 5 nhằm tăng mức độ quan trọng của hai class này trong đánh giá. Áp dụng cùng trọng số và ngưỡng BEV IoU 0.3 cho cả hai phiên bản.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | 7231 | 8658 | 83.52% |
| v2 | 6762 | 8658 | 78.10% |

Recall có trọng số giảm 5.42 điểm phần trăm, lớn hơn mức giảm 3.59 điểm phần trăm của Recall thường.

IDSW tăng từ 49 lên 94, tương ứng tăng 45 lần đổi ID, khoảng 91.84%.

## Quyết định: Hold

Tạm dừng phát hành v2 cho đến khi kiểm chứng nguyên nhân suy giảm Recall, đặc biệt ở class 5, và cải thiện độ ổn định tracking.

Chi tiết trong ket-qua/decision.md.