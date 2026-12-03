# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

Cả bốn phase dùng trọng số khởi tạo `yolo26n.pt` và cùng bộ test cố định gồm 30 ảnh. Trong 95 box test có 80 car, 5 truck và 10 pedestrian.

Danh sách 20 ảnh vòng 0 khớp với kết quả của `init --seed 42`. Công cụ xáo trộn ảnh trong từng đoạn ghi, lấy luân phiên giữa các đoạn và loại các khung hình quá gần nhau. Cách chọn này giúp tập train ban đầu có ảnh từ nhiều đoạn và có thể tái lập trước khi dùng model để chọn ảnh. Tôi dùng cùng hướng dẫn gán nhãn của lớp cho bộ test và tất cả các vòng train, không bổ sung quy ước riêng.

## 2. Kết quả từng phase

AP50 đánh giá từng lớp ở ngưỡng IoU 0,50. mAP50 là trung bình AP50 của ba lớp có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.679 | 0.796 | 0.821 | 0.808 | 0.859 | 0.305 | 0.873 |
| round0 | 20 | 0.817 | 0.874 | 0.874 | 0.874 | 0.908 | 0.816 | 0.727 |
| round1 | 35 | 0.837 | 0.867 | 0.895 | 0.881 | 0.919 | 0.775 | 0.817 |
| round2 | 50 | 0.845 | 0.859 | 0.895 | 0.876 | 0.926 | 0.775 | 0.833 |

## 3. Từng vòng active learning

| Vòng | Đã duyệt / đã chọn | Giữ | Chỉnh box | Đổi lớp | Thêm | Xóa | Ảnh bất định tiêu biểu |
|---|---:|---:|---:|---:|---:|---:|---|
| round1 | 15/15 | 41 | 19 | 0 | 8 | 9 | d19_207.jpg (0,9405) |
| round2 | 15/15 | 40 | 7 | 0 | 4 | 0 | d19_088.jpg (0,8246) |

Vòng 0 lấy mẫu theo đoạn ghi. Từ vòng 1, model chấm điểm các ảnh còn lại trong pool. Hai ảnh trong bảng có điểm bất định cao vì các box đóng góp nhiều nhất vào điểm ảnh có độ tin cậy gần 0,5. Vòng 1 cần chỉnh vị trí 19 box và xóa 9 box. Vòng 2 vẫn cần thêm 4 box bị bỏ sót dù không phải xóa box nào.

## 4. Phân tích

mAP50 tăng mạnh nhất sau 20 ảnh đầu tiên, từ 0,6792 lên 0,8167. Sau hai lần bổ sung 15 ảnh, chỉ số lần lượt đạt 0,8370 và 0,8449. Vòng 2 có mAP50 cao nhất. Ở ngưỡng tính precision và recall, recall giữ ở 0,8947 từ vòng 1 sang vòng 2, còn precision giảm từ 0,8673 xuống 0,8586, khiến F1 giảm nhẹ.

So với baseline, AP50 vòng 2 tăng 47,04 điểm phần trăm ở truck và 6,66 điểm ở car. Truck cải thiện nhiều nhất nhưng đạt đỉnh ngay ở vòng 0. Baseline có tới 11 dự đoán truck dương tính giả trên bộ test chỉ có 5 box truck, nên việc giảm dự đoán thừa là một hướng giải thích cần kiểm tra. Pedestrian có mức thay đổi kém nhất: AP50 phục hồi từ 0,7271 ở vòng 0 lên 0,8334 ở vòng 2, vẫn thấp hơn baseline 3,98 điểm phần trăm. Với chỉ 10 box pedestrian, một vài trường hợp khó có thể ảnh hưởng rõ đến kết quả.

- **Bỏ sót, d19_035.jpg.** Nhãn test có một car tại (186,150)–(204,166). CSV vòng 2 không có dự đoán car cho ảnh này ở ngưỡng xuất 0,25. Xe chỉ chiếm 18 × 16 pixel, nên kích thước nhỏ có thể làm giảm độ tin cậy.
- **Nhận nhầm, d19_024.jpg.** Model phát hiện truck đã gán nhãn với độ tin cậy 0,6418 và dự đoán thêm một truck nhỏ hơn ở vùng chồng lấn với độ tin cậy 0,3312. Model có thể đã coi một phần của cùng chiếc xe là một xe khác.

## 5. Giới hạn

Bộ test chỉ gồm 30 ảnh từ ba đoạn ghi. Các khung hình cùng đoạn có thể tương tự về góc máy, ánh sáng và bối cảnh. Chỉ riêng lớp truck có 5 box, nên kết quả nhạy với từng dự đoán. Cần thêm các đoạn ghi độc lập để đánh giá khả năng khái quát sang điều kiện khác.

Bài dừng ở vòng 2 sau khi hoàn thành hai vòng active learning bắt buộc, với 50 ảnh train. Nếu có thêm hai giờ, ưu tiên kiểm tra nhãn của người đi bộ và xe nhỏ trong tập train, duyệt vòng 3 rồi đánh giá lại trên cùng bộ test đã chốt.
