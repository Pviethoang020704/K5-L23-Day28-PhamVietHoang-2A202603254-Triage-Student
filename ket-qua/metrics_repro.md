# T2 – Tái lập kết quả đánh giá

- Người thực hiện: Phạm Việt Hoàng
- MSSV: 2A202603254
- Mã nhóm: PVH-2A202603254
- Ngưỡng đánh giá: BEV IoU ≥ 0.3

## 1. Kết quả đánh giá tổng hợp

| Chỉ số | Model v1 | Model v2 | Chênh lệch |
|---|---:|---:|---:|
| GT | 6816 | 6816 | 0 |
| Pred | 5869 | 5673 | -196 |
| TP | 5683 | 5438 | -245 |
| FN | 1133 | 1378 | +245 |
| FP | 186 | 235 | +49 |
| Recall | 83.4% | 79.8% | -3.6 điểm % |
| Precision | 96.8% | 95.9% | -0.9 điểm % |
| IDSW | 49 | 94 | +45 |
| Frag | 207 | 225 | +18 |

## 2. Kiểm chứng công thức

Model v1:

- Recall = 5683 / 6816 = 83.4%.
- Precision = 5683 / 5869 = 96.8%.

Model v2:

- Recall = 5438 / 6816 = 79.8%.
- Precision = 5438 / 5673 = 95.9%.

## 3. So sánh theo sequence

| Sequence | Recall v1 | Recall v2 | IDSW v1 | IDSW v2 | Frag v1 | Frag v2 |
|---|---:|---:|---:|---:|---:|---:|
| sequence_01 | 86.1% | 81.2% | 18 | 25 | 57 | 62 |
| sequence_02 | 91.5% | 86.3% | 0 | 11 | 26 | 32 |
| sequence_03 | 75.2% | 71.4% | 12 | 22 | 33 | 34 |
| sequence_04 | 78.1% | 75.3% | 10 | 20 | 50 | 54 |
| sequence_05 | 85.8% | 84.2% | 9 | 16 | 41 | 43 |

## 4. Nhận xét

- Recall giảm trên cả 5 sequence.
- Sequence_02 có mức giảm Recall lớn nhất, từ 91.5% xuống 86.3%.
- Sequence_03 có Recall thấp nhất ở cả hai phiên bản.
- Số lần chuyển đổi sai ID tăng 45 lần, tương đương 91.8% so với v1.
- Số lần gián đoạn theo dõi tăng từ 207 lên 225, tương đương 8.7%.
- Model v2 bỏ sót thêm 245 đối tượng và phát sinh thêm 49 dự đoán sai.

## 5. Kết luận sơ bộ

Model v2 suy giảm cả khả năng phát hiện và theo dõi vật thể so với v1. Tuy nhiên, chưa đủ bằng chứng để xác định nguyên nhân gốc thuộc Model, Label, Sensor hay Process. Cần tiếp tục phân tích theo lát dữ liệu và phân loại episode lỗi trước khi đưa ra quyết định phát hành.