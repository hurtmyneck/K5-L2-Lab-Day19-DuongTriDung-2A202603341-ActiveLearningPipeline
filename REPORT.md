# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo**: yolo26n.pt
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh, 83 box: `car` 66, `truck` 8, `pedestrian` 9.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: 
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): không có quy ước tự thêm

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model    | Ảnh train | mAP50 | Precision | Recall |    F1 | AP50 car | AP50 truck | AP50 pedestrian |
| -------- | --------: | ----: | --------: | -----: | ----: | -------: | ---------: | --------------: |
| baseline |         0 | 0.627 |     0.694 |  0.819 | 0.751 |    0.812 |      0.415 |           0.654 |
| round0   |        20 | 0.628 |     0.763 |  0.699 | 0.730 |    0.809 |      0.438 |           0.636 |
| round1   |        35 | 0.582 |     0.703 |  0.771 | 0.736 |    0.800 |      0.470 |           0.476 |
| round2   |        50 | 0.560 |     0.688 |  0.771 | 0.727 |    0.827 |      0.440 |           0.412 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng   | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
| ------ | ---------------------------------: | ----------------------------------------- | -------------------------------------------------- |
| round1 |                              15/15 | 55/1/0/3/3                                | d19_006: model phân vân do vật dễ nhầm lớp         |
| round2 |                              15/15 | 38/1/0/1/3                                | d19_141: model phân vân do khó xác định vật thể    |

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có) mAP50 từ 0,627 xuống 0,560
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? cải thiện nhất là car do đây là lớp dễ xác định
- **Lỗi theo ID ảnh** (một ví dụ bỏ sót và một ví dụ nhận nhầm nếu có, kèm giả thuyết cho từng lỗi): ảnh bị bỏ sót do xe đen ở trong bóng đen, khó xác định vị trí
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? đa phần là giống nhau, chủ yếu mô hình thiếu do không nhận ra các vật thể khó

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? 
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? Dừng ở vòng 2 vì không đủ thời gian
