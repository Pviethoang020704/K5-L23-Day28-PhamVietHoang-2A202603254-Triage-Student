# Quyết định — Nhóm PVH-2A202603254

| Đối tượng | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | Hold | Recall giảm 3.59 điểm phần trăm; Weighted Recall giảm 5.42 điểm phần trăm; IDSW tăng từ 49 lên 94 | Đội mô hình kiểm tra class 5, cải thiện tracking và đánh giá lại trên cùng bộ dữ liệu |
| Bộ nhãn sequence_01 | Hold | Recall v2 đạt 81.2%, giảm từ 86.1% | Đội nhãn kiểm chứng các lỗi nghi ngờ trước khi xác nhận chất lượng |
| Bộ nhãn sequence_02 | Hold | Recall v2 đạt 86.3%, giảm từ 91.5% | Kiểm tra nguyên nhân bỏ sót và thay đổi ID |
| Bộ nhãn sequence_03 | Hold | Recall v2 đạt 71.4%, thấp nhất trong 5 sequence | Ưu tiên kiểm tra chất lượng nhãn, mô hình và dữ liệu cảm biến |
| Bộ nhãn sequence_04 | Hold | Recall v2 đạt 75.3%, IDSW tăng từ 10 lên 20 | Kiểm chứng lỗi nhãn và nguyên nhân mất ổn định tracking |
| Bộ nhãn sequence_05 | Hold | Recall v2 đạt 84.2%, IDSW tăng từ 9 lên 16 | Kiểm chứng lỗi nhãn và đánh giá kết quả sau sửa |

## Điều kiện xem xét Release

- Recall thường và Recall có trọng số được cải thiện.
- IDSW giảm và độ ổn định tracking được kiểm chứng.
- Các lỗi nhãn đã xác nhận được xử lý.
- Kết quả đánh giá lại sử dụng cùng bộ dữ liệu, trọng số và giao thức matching.

Các chỉ số Recall và IDSW chưa đủ để kết luận riêng về chất lượng nhãn của từng sequence. Quyết định Hold đối với bộ nhãn mang tính bảo thủ trong khi chờ kiểm chứng và kết quả chấm sửa nhãn từ Coach.