# Cắt lát — Nhóm PVH-2A202603254

Người thực hiện: Phạm Việt Hoàng – 2A202603254.

## 1. Phương pháp

- Phân tích trên cả 5 sequence.
- Sử dụng BEV IoU >= 0,3.
- Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2.
- Hộp nhãn được tính vào tử số khi lab_match >= 0.
- Khoảng cách tính từ tâm hộp nhãn tới xe ego.
- Số điểm LiDAR lấy từ support.csv với src=label, ghép theo frame và ID nhãn.
- Gần khoảng đứt dữ liệu được định nghĩa là trong phạm vi ±3 frame.
- Đầu, giữa và cuối sequence được chia theo ba khoảng frame bằng nhau.

## 2. Kết quả cắt lát

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
|---|---|---|---|---|
| 0–10 m | d < 10 m | 92,31% (492/533) | 91,18% (486/533) | Giảm 1,13 điểm % |
| 10–30 m | 10 ≤ d < 30 m | 86,89% (2121/2441) | 79,89% (1950/2441) | Giảm 7,01 điểm % |
| Từ 30 m | d ≥ 30 m | 79,91% (3070/3842) | 78,14% (3002/3842) | Giảm 1,77 điểm % |
| Class 1 | cls = 1 | 82,84% (3808/4597) | 82,38% (3787/4597) | Giảm 0,46 điểm % |
| Class 2 | cls = 2 | 90,99% (202/222) | 90,99% (202/222) | Không đổi |
| Class 3 | cls = 3 | 80,65% (125/155) | 80,65% (125/155) | Không đổi |
| Class 4 | cls = 4 | 83,86% (1107/1320) | 82,80% (1093/1320) | Giảm 1,06 điểm % |
| Class 5 | cls = 5 | 84,48% (441/522) | 44,25% (231/522) | Giảm 40,23 điểm % |
| Dưới 8 điểm LiDAR | n_points < 8 | 8,22% (73/888) | 8,00% (71/888) | Cả hai đều rất thấp |
| Từ 8 điểm LiDAR | n_points ≥ 8 | 94,64% (5610/5928) | 90,54% (5367/5928) | Giảm 4,10 điểm % |
| Gần gap | Trong phạm vi ±3 frame | 87,60% (1448/1653) | 83,91% (1387/1653) | Giảm 3,69 điểm % |
| Xa gap | Ngoài phạm vi ±3 frame | 82,03% (4235/5163) | 78,46% (4051/5163) | Giảm 3,56 điểm % |
| Đầu sequence | 1/3 đầu | 88,00% (2427/2758) | 83,76% (2310/2758) | Giảm 4,24 điểm % |
| Giữa sequence | 1/3 giữa | 83,16% (1808/2174) | 79,21% (1722/2174) | Giảm 3,96 điểm % |
| Cuối sequence | 1/3 cuối | 76,86% (1448/1884) | 74,63% (1406/1884) | Giảm 2,23 điểm % |
| Tổng hợp | Toàn bộ hộp nhãn | 83,38% (5683/6816) | 79,78% (5438/6816) | Giảm 3,59 điểm % |

Không có hộp nhãn thiếu thông tin support. Các lát phân tích đều có mẫu số lớn hơn 30.

## 3. Phân tích theo thời gian

| Sequence | Frame có ít nhất 2 track bị bỏ sót v1 | v2 | Số track bỏ sót tối đa/frame v1 | v2 | Frame nhiều lỗi gần gap v1 | v2 |
|---|---|---|---|---|---|---|
| sequence_01 | 47/60 | 53/60 | 14 | 16 | 0 | 0 |
| sequence_02 | 26/60 | 35/60 | 6 | 10 | 2 | 3 |
| sequence_03 | 36/60 | 43/60 | 33 | 33 | 9 | 10 |
| sequence_04 | 39/60 | 46/60 | 27 | 31 | 9 | 10 |
| sequence_05 | 45/60 | 48/60 | 22 | 22 | 19 | 22 |
| Tổng | 193/300 | 225/300 | 33 | 33 | 39 | 45 |

- Số frame có ít nhất 2 track bị bỏ sót tăng từ 193/300 lên 225/300.
- Sequence_03 có thời điểm 33 track cùng bị bỏ sót trong một frame.
- Sequence_05 có nhiều frame bỏ sót đồng thời gần khoảng đứt dữ liệu nhất.
- Recall thấp nhất ở cuối sequence đối với cả hai phiên bản, nhưng mức suy giảm giữa hai phiên bản lớn nhất ở đầu sequence.
- Chênh lệch Recall giữa v1 và v2 ở vùng gần gap và xa gap tương đối giống nhau. Chưa đủ bằng chứng để quy toàn bộ suy giảm cho lỗi quy trình.

## 4. Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5 suy giảm mạnh nhất, từ 84,48% (441/522) xuống 44,25% (231/522), tương đương 40,23 điểm phần trăm.

Class 5 đóng góp 210/245, tương đương 85,71% tổng số TP bị giảm giữa hai phiên bản.

Xét theo khoảng cách, lát 10–30 m suy giảm mạnh nhất, với 171 TP bị giảm và Recall giảm 7,01 điểm phần trăm.

Đây là hai lát cần ưu tiên điều tra nguyên nhân gốc.

## 5. Lát nào có recall thấp ở cả hai bản?

Lát dưới 8 điểm LiDAR có Recall rất thấp ở cả v1 và v2, lần lượt là 8,22% (73/888) và 8,00% (71/888).

Mức chênh lệch chỉ 0,23 điểm phần trăm. Điều này gợi ý hạn chế về tín hiệu cảm biến hoặc chất lượng dữ liệu có thể tồn tại ở cả hai phiên bản, thay vì chỉ là lỗi mới của v2.

Cần kiểm tra BEV và bằng chứng từng episode trước khi kết luận nguyên nhân SNS.

## 6. Kết luận

Chỉ số tổng hợp che khuất mức suy giảm nghiêm trọng của Class 5. Cần ưu tiên điều tra Class 5, khoảng cách 10–30 m và các frame có nhiều track đồng thời gặp lỗi.

Chưa đủ bằng chứng để xác định nguyên nhân gốc cuối cùng. Tiếp tục thực hiện T4 để phân biệt MDL, LBL, SNS và PRC.