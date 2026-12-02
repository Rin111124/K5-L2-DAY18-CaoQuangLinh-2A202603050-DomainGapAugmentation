# Báo cáo Day 18

- **MSSV** 2A202603050
- **Fork GitHub** [Repo Day 18](https://github.com/Rin111124/K5-L2-Lab-Day18-CaoQuangLinh-2A202603050-DomainGap-Augmentation)
- **Môi trường train** Windows trên máy cá nhân, CPU AMD Ryzen 5 5600H.

## 1. Dữ liệu và rà nhãn

| Tập ảnh thật | Số ảnh | Giữ nguyên | Chỉnh | Thêm | Xóa | car sau rà | person sau rà |
|---|---:|---:|---:|---:|---:|---:|---:|
| test_real | 24 | 141 | 0 | 1 | 2 | 109 | 33 |
| real_train | 30 | 148 | 0 | 3 | 29 | 138 | 13 |

Bảng ghi số box so với nhãn sơ bộ của YOLO26x. Trong `r047.jpg`, hai box `car` cùng bám vào mép ca-pô của xe mang camera ở đáy ảnh. Hai box này đã được xóa. Trường hợp khó hơn nằm trong `r058.jpg`: người đi bộ ở bên phải chiếc sedan đen đứng gần nhau, phần thân và chân chồng lên nhau. Sau lần rà cuối, ảnh này có chín box, tăng hai box so với lần rà đầu. Có thể đối chiếu hai trường hợp trong [ảnh tổng hợp nhãn train](results/train_labels.jpg).

## 2. Baseline và domain gap

Domain gap (điểm AP50): 48.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 55.6 | 61.3 | 50.0 | 84.1 |
| synth_only | 51.5 | 50.8 | 52.3 | 100.0 |

Trong `r011.jpg`, baseline `synth_only` phát hiện được ô tô trắng ở giữa đường nhưng bỏ sót xe tải thùng ở phía trái ảnh. Trong ảnh thật này, nhiều vật thể xuất hiện sát nhau dưới bóng cây. Ở ảnh mô phỏng `g001.jpg`, người đi bộ hiện rõ trên nền đường trống và cách xa ô tô. Trên 24 ảnh thật, recall của `synth_only` đạt 32.4% ở ngưỡng tin cậy 0.25, so với 54.9% của `real_only`.

## 3. Quá trình thử nghiệm

Cả bốn lượt đều dùng 30 ảnh thật, seed 0 và cùng cấu hình train của baseline. Ảnh mô phỏng được lấy từ toàn bộ 448 ảnh CARLA theo thứ tự do seed xác định. Không áp dụng bộ lọc thời tiết hay danh sách loại ảnh. Nhóm 100 ảnh là tập con của nhóm 200 ảnh và được giữ cố định từ `thu2` đến `thu4`.

| Lượt | Giả thuyết và thay đổi | AP50 thật | Quyết định sau lượt |
|---|---|---:|---|
| thu1 | Thêm 200 ảnh CARLA để tăng độ đa dạng của cảnh train. | 66.5 | Tăng 10.9 điểm so với real_only. Thử giảm lượng CARLA để xem 100 ảnh có đủ hay không. |
| thu2 | Giảm còn 100 ảnh CARLA để tăng tỉ lệ ảnh thật. | 62.1 | Giảm 4.4 điểm so với thu1. Giữ đúng tập này để đo tác động riêng của lật ngang. |
| thu3 | Lật ngang với xác suất 0.5 để xe và người xuất hiện ở cả hai phía khung hình. | 67.3 | Tăng 5.2 điểm so với thu2. Giữ phép lật và thử thêm mosaic để thay đổi bối cảnh quanh vật thể. |
| thu4 | Thêm mosaic với xác suất 0.5 để thử khả năng phát hiện vật thể nhỏ trong cảnh ghép. | 70.8 | Tăng 3.5 điểm so với thu3. Đưa thu4 sang bước chọn cấu hình vì có AP50 thật cao nhất trong bốn lượt. |

Trong ô `r059.jpg` của [batch thu2](results/thu2_batch.jpg) và [batch thu3](results/thu3_batch.jpg), dãy xe đổi từ trái sang phải khi lật, các box đi theo xe. Trong [batch thu4](results/thu4_batch.jpg), ô mang tên `r059.jpg` ghép một đoạn đường thật với cảnh CARLA. Người đứng trước xe buýt vẫn nhận ra được và có box bao quanh. So với thu3, AP50 người tăng từ 63.4 lên 71.3, còn AP50 xe giảm từ 71.3 xuống 70.3. [Ảnh lỗi của thu4](results/thu4_misses.jpg) vẫn có nhiều khung đỏ quanh các vật thể ở xa trong `r028.jpg`.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 55.6 | 61.3 | 50.0 | 54.9 | 76.5 | 84.1 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 51.5 | 50.8 | 52.3 | 32.4 | 95.8 | 100.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 70.8 | 70.3 | 71.3 | 61.3 | 81.3 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 67.3 | 71.3 | 63.4 | 59.2 | 80.8 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 66.5 | 67.8 | 65.3 | 58.5 | 81.4 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 62.1 | 66.1 | 58.2 | 58.5 | 79.0 | 98.1 |

**Cấu hình đã chọn là `thu4`**, dùng 30 ảnh thật, 100 ảnh CARLA, lật ngang và mosaic. Trên 24 ảnh thật, cấu hình này đạt 70.8 AP50, tăng 15.2 điểm so với mức 55.6 của `real_only`. Mức tăng lớn hơn ở người đi bộ (+21.3 điểm) so với ô tô (+9.0 điểm). Nếu chỉ xét ô tô, `thu3` đạt 71.3, cao hơn `thu4` một điểm.

Cả bốn thử nghiệm đều được so sánh trên cùng 24 ảnh thật và dùng một seed. Việc chọn cấu hình có điểm cao nhất trên chính tập này có thể làm mức cải thiện quan sát được cao hơn khi gặp cảnh đường mới. Mức tăng trên tập chấm riêng của Coach cần được đo độc lập.
