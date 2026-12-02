# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603258
Link fork GitHub: https://github.com/NGUYENTHANHDATHH/K5-L2-DAY18-NguyenThanhDat-2A202603258-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): https://www.kaggle.com/code/tkhngngoa/notebookf661db603b

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

test: 91 car, 31 person · so với gán sẵn: giữ nguyên 122, chỉnh 0, thêm 0, xóa 21
train: 128 car, 13 person · so với gán sẵn: giữ nguyên 137, chỉnh 2, thêm 2, xóa 38

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 58.1

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật |  car | person | Recall | Precision | AP50 synth |
| ---------- | -------------- | ---: | ----: | -----: | --------: | ---: | -----: | -----: | --------: | ---------: |
| real_only  | 30+0+0         |  400 |   480 |     10 |      66.0 | 71.5 |   60.6 |   63.1 |      77.8 |       83.3 |
| synth_only | 0+448+0        |  400 |   480 |     10 |      37.4 | 44.3 |   30.5 |   28.7 |      83.3 |       95.5 |

Model `synth_only` đạt AP50 95.5 trên ảnh mô phỏng nhưng chỉ 37.4 trên ảnh thật. Domain gap là 58.1 điểm, trong khi `real_only` chỉ có 30 ảnh train vẫn đạt 66.0 trên ảnh thật. Recall trên ảnh thật chỉ 28.7, nghĩa là model bỏ sót phần lớn vật thể, còn precision 83.3 cho thấy khi đã đoán thì thường đoán đúng.

Trong `results/synth_only_misses.jpg`, ảnh `r026.jpg` bị bỏ sót gần như toàn bộ xe: cả hàng xe đỗ nhỏ ở xa lẫn chiếc bán tải trắng lớn ở góc phải bị cắt mép khung hình. Ở `r020.jpg`, model chỉ tìm được vài xe ở giữa đường và một người, nhưng bỏ sót các xe đỗ nhỏ hai bên lề.

Một khác biệt giữa hai nguồn ảnh: ảnh CARLA có ánh sáng đều, màu bão hòa và vật thể sắc nét. Ảnh thật có bầu trời cháy sáng, bóng cây đổ tối, xe ở xa bị nhòe và thường bị che hoặc cắt mép, nên đặc trưng học từ ảnh mô phỏng không chuyển sang ảnh thật được.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Mốc so sánh là `real_only` với AP50 thật 66.0. Mỗi lượt chỉ đổi một yếu tố so với lượt trước, seed 0, `iterations` 400, `imgsz` 480, `freeze` 10.

| Lượt | So với lượt trước             | Thật+Synth+Aug | AP50 thật | Δ so với real_only |  car | person |
| ---- | ----------------------------- | -------------- | --------: | -----------------: | ---: | -----: |
| thu1 | real_only + 200 ảnh synth     | 30+200+0       |      66.3 |               +0.3 | 74.1 |   58.6 |
| thu2 | synth 200 → 100               | 30+100+0       |      62.7 |               −3.3 | 76.3 |   49.1 |
| thu3 | thu2 + `fliplr`, `hsv_v`      | 30+100+0       |      66.5 |               +0.5 | 72.5 |   60.6 |
| thu4 | thu3 + `offline.style: "fda"` | 30+100+100     |      67.0 |               +1.0 | 77.2 |   56.7 |

**thu1 – trộn 200 ảnh mô phỏng.** Giả thuyết: thêm ảnh synth giúp model thấy nhiều `person` hơn, vì tập train thật chỉ có 13 box `person`. Ảnh synth được lấy ngẫu nhiên, không lọc. Kết quả: AP50 thật đạt 66.3, chỉ hơn `real_only` 0.3 điểm. AP50 `car` tăng từ 71.5 lên 74.1, nhưng AP50 `person` giảm từ 60.6 xuống 58.6, nên giả thuyết về `person` không đúng. Trong `results/thu1_misses.jpg`, ảnh 1 vẫn bỏ sót 3 vật thể. Quyết định: thử giảm số ảnh synth ở lượt sau để xem ảnh mô phỏng có đang lấn át ảnh thật không.

**thu2 – giảm còn 100 ảnh mô phỏng.** Giả thuyết: ít ảnh synth hơn thì ảnh thật chiếm tỉ trọng lớn hơn trong mỗi batch, nên model ít bị kéo về phong cách mô phỏng. Kết quả: AP50 thật giảm còn 62.7, thấp hơn `real_only` 3.3 điểm và thấp hơn `thu1` 3.6 điểm. Nguyên nhân chính là AP50 `person` tụt xuống 49.1, trong khi `car` vẫn ở mức 76.3. Vậy giả thuyết bị bác bỏ: với chỉ 13 box `person` thật, model cần nhiều ảnh synth hơn để học lớp này. Quyết định: vẫn dùng mức 100 ảnh synth làm nền cho các lượt augmentation, vì lượt này nhanh hơn và dễ thấy tác động của augmentation khi điểm nền thấp. Nếu augmentation có ích, sẽ thử lại với 200 ảnh.

**thu3 – augmentation đơn giản.** Giả thuyết: lật ngang và đổi độ sáng làm tăng độ đa dạng của 30 ảnh thật mà không làm hỏng box. Thay đổi: `augment.fliplr` = 0.5, `augment.hsv_v` =0.4 . Trong `results/thu3_batch.jpg`, ảnh 2 ảnh bị tối . Kết quả: AP50 thật đạt 66.5, cao hơn `thu2` 3.8 điểm và cao hơn `real_only` 0.5 điểm. AP50 `person` hồi phục từ 49.1 lên 60.6, cho thấy augmentation đơn giản bù được phần thiếu hụt khi chỉ dùng 100 ảnh synth. Quyết định: giữ `fliplr` và `hsv_v` cho lượt sau.

**thu4 – augmentation nâng cao.** Giả thuyết: chuyển màu ảnh synth về gần ảnh thật bằng FDA sẽ thu hẹp domain gap. Màu tham chiếu chỉ lấy từ ảnh `real_train`, không dùng `test_real`. Thay đổi: `offline.copies` = 1, `offline.style` = `"fda"`, `offline.apply_to` = `"synth"`, tạo thêm 100 ảnh synth đã đổi màu. So sánh bên trái và bên phải trong `results/thu4_augmented.jpg` Kết quả: AP50 thật đạt 67.0, cao nhất trong các lượt, hơn `thu3` 0.5 điểm và hơn `real_only` 1.0 điểm. AP50 `car` lên 77.2, nhưng `person` giảm từ 60.6 xuống 56.7. Mức tăng tổng chỉ 0.5 điểm trên 24 ảnh nên có thể là nhiễu.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật |  car | person | Recall | Precision | AP50 synth |
| ---------- | -------------- | ---: | ----: | -----: | --------: | ---: | -----: | -----: | --------: | ---------: |
| real_only  | 30+0+0         |  400 |   480 |     10 |      66.0 | 71.5 |   60.6 |   63.1 |      77.8 |       83.3 |
| synth_only | 0+448+0        |  400 |   480 |     10 |      37.4 | 44.3 |   30.5 |   28.7 |      83.3 |       95.5 |
| thu4       | 30+100+100     |  400 |   480 |     10 |      67.0 | 77.2 |   56.7 |   58.2 |      81.6 |      100.0 |
| thu3       | 30+100+0       |  400 |   480 |     10 |      66.5 | 72.5 |   60.6 |   58.2 |      74.0 |       99.7 |
| thu1       | 30+200+0       |  400 |   480 |     10 |      66.3 | 74.1 |   58.6 |   58.2 |      88.8 |       99.8 |
| thu2       | 30+100+0       |  400 |   480 |     10 |      62.7 | 76.3 |   49.1 |   59.8 |      85.9 |       97.7 |

**Cấu hình đã chọn: `thu4`** gồm 30 ảnh thật, 100 ảnh synth và 100 bản sao synth đổi màu bằng FDA, cộng `fliplr` 0.5 và `hsv_v` 0.4. Lượt này đạt AP50 thật 67.0, cao hơn `real_only` (66.0) **1.0 điểm**, và có AP50 `car` cao nhất (77.2, hơn `real_only` 5.7 điểm).

Domain gap trên ảnh thật thu hẹp rõ: `synth_only` chênh 58.1 điểm giữa ảnh synth và ảnh thật, còn `thu4` chỉ chênh 33.0 điểm (100.0 so với 67.0). Như vậy ảnh thật trong tập train và FDA giúp model bớt phụ thuộc vào phong cách mô phỏng. Ngược lại, AP50 synth của `thu4` đạt 100.0, cho thấy model vẫn khớp với ảnh mô phỏng tốt hơn nhiều so với ảnh thật.

Kết luận là trộn synthetic có ích cho `car`, nhưng chưa có ích cho `person`. Cả bốn lượt đều có AP50 `person` không vượt `real_only` (60.6), và recall cũng giảm từ 63.1 xuống 58.2. Có thể người trong ảnh mô phỏng khác người thật về tỉ lệ, tư thế và độ chi tiết, nên model học thêm được rất ít cho lớp này.

**Giới hạn của bằng chứng:** cấu hình được chọn trên chính 24 ảnh `test_real` dùng để so các lượt. Vì vậy điểm 67.0 có thể bị đánh giá cao hơn thực tế, do đã chọn lượt may mắn khớp với tập ảnh này. Tập test chỉ có 31 box `person`, nên mỗi box đúng hay sai làm AP50 `person` đổi vài điểm. Mỗi lượt cũng chỉ chạy một seed (0). Chênh lệch 1.0 điểm giữa `thu4` và `real_only`, hay 0.5 điểm giữa `thu4` và `thu3`, nằm trong mức dao động có thể do ngẫu nhiên. Để khẳng định, cần chạy lại vài seed và đánh giá trên một tập ảnh thật riêng, ví dụ tập chấm của Coach.
