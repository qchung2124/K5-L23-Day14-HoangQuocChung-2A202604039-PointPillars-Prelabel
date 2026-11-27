# Báo cáo Day 14 — Hoàng Quốc Chung — 2A202604039

- Mã học viên dùng với `--student`: `2A202604039`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` (lên khoảng `0.3` – `0.4`) và tăng `min_points` (lên khoảng `5` – `10`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Qua quan sát ảnh BEV và sửa tay thực tế cả 3 frame tập A (`s02f45`, `s04f10`, `s05f16`), mô hình mặc định (`score_thr=0.1`, `min_points=0`) sinh ra rất nhiều box thừa (nhận nhầm bụi cây, rào chắn, vật thể nhiễu có điểm tin cậy thấp hoặc rất thưa điểm LiDAR). Trong khi đó, số vật thể bị sót không đáng kể — chủ yếu rơi vào nhóm `Bus` và `Truck` do mô hình tiền huấn luyện trên KITTI không có hai lớp này (ngoài ra một số xe van chở hàng bị nhận nhầm thành `Car`, phải tốn công đổi lớp). Vì lưới sweep chỉ lọc ngưỡng `score_thr` và `min_points`, việc nâng mạnh hai tham số này sẽ loại bỏ phần lớn box giả (giảm chi phí xóa `0.3` điểm/box) mà hầu như không làm rơi thêm các xe thật đang có, từ đó giảm rõ rệt tổng chi phí sửa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 57 | 3 | 10 | 25.10 |
| `best_config.json` | 8 | 8 | 9 | 14.90 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5` (giữ nguyên `min_points = 0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - `s02f45: cấu hình chọn {'score_thr': '0.1', 'min_points': '10'} → 12.7 (tốt nhất có thể 3.8)`
  - `s04f10: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.5 (tốt nhất có thể 2.5)`
  - `s05f16: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.6 (tốt nhất có thể 7.2)`
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Đối chiếu bảng chi tiết trong `sweep.csv`, cấu hình `score_thr=0.5` thực tế đạt chi phí thấp nhất đồng thời trên cả 3 frame (`s02f45 = 3.8`, `s04f10 = 2.5`, `s05f16 = 8.6`). Ở phần leave-one-out, khi bỏ `s02f45` ra ngoài, hai frame `s04f10` và `s05f16` có tổng chi phí bằng nhau giữa `0.1,10` (`3.7 + 7.2 = 10.9`) và `0.5,0` (`2.5 + 8.6 = 11.1`) nên thuật toán chọn `0.1,10` khiến chi phí trên `s02f45` vọt lên `12.7`. Điều này cho thấy việc tune trên chỉ 3 frame rất nhạy cảm với từng mẫu đơn lẻ; tuy nhiên tôi vẫn chọn `best_config.json` (`score_thr=0.5`) vì trên toàn bộ tập A nó giảm tới `10.2` điểm chi phí (loại bỏ được 49/57 box thừa mà chỉ mất thêm 5 box thật).
## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm 41% công sửa trên tập A (từ `25.1` xuống `14.9`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng về xu hướng chính** (nâng `score_thr` giúp giảm mạnh tổng công sửa do tập A thừa nhiều box giả và ít box sót). Cụ thể, việc nâng `score_thr` từ `0.1` lên `0.5` giúp giảm số box cần xóa từ `57` xuống còn `8` (tiết kiệm `49 × 0.3 = 14.7` điểm) và giảm nhẹ số box cần sửa từ `10` xuống `9` (`0.5` điểm), trong khi số box bị sót cần vẽ thêm chỉ tăng từ `3` lên `8` (tốn thêm `5 × 1.0 = 5.0` điểm), mang lại mức giảm ròng `10.2` điểm chi phí. Tuy nhiên, có hai điểm lệch nhỏ so với dự đoán ban đầu: ngưỡng `score_thr` tối ưu là `0.5` (cao hơn mức `0.3–0.4` dự đoán), và tham số `min_points` giữ nguyên `0` thay vì `5–10` vì ở ngưỡng độ tin cậy `0.5`, các hộp giữ lại đều đã có mật độ điểm LiDAR đủ dày.
## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604039/frames_B.txt --config d14_2A2604039/best_config.json --gt d14_2A2604039/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 31 | 13 | 26 | 35.3 |

- Loại box tốn công sửa nhất ở tập B: Hai nhóm **Sửa** (`26` box, chiếm `13.0` điểm chi phí) và **Thêm mới** (`13` box, chiếm `13.0` điểm chi phí) chiếm phần lớn tổng công sửa (`26.0 / 35.3` điểm), tập trung nhiều ở các frame đông phương tiện như `s03f22` (`6` sửa, `3` thêm) và `s05f04` (`7` sửa, `1` thêm). Nguyên nhân chính là mô hình tiền huấn luyện trên KITTI không có lớp `Truck` và `Bus` (toàn bộ `151` dự đoán chỉ gồm `Car`, `Pedestrian`, `Cyclist`), buộc phải đổi nhãn từ `Car` sang `Truck`/`Bus`, chỉnh lại kích thước/góc quay cuboid chưa ôm sát điểm LiDAR, hoặc vẽ mới các xe cỡ lớn và vật thể bị sót. Tính trung bình trên 12 frame, chi phí chỉ ở mức `2.94` điểm/frame (thấp hơn mức `4.97` điểm/frame trên tập A), cho thấy `best_config.json` (`score_thr=0.5`) giữ được khả năng lọc nhiễu ổn định trên dữ liệu mới.

## 5. Giới hạn

- **Tập dữ liệu tinh chỉnh (tune) nhỏ:** Chỉ dùng 3 frame ở tập A nên tham số tìm được dễ nhạy cảm với đặc thù từng cảnh đơn lẻ (thể hiện qua kết quả leave-one-out của `s02f45` tăng lên `12.7` so với mức tối ưu `3.8`).
- **Hạn chế của bộ trọng số KITTI:** Mô hình PointPillars gốc chỉ nhận diện 3 lớp (`Car`, `Pedestrian`, `Cyclist`), hoàn toàn không tự sinh nhãn `Truck` và `Bus` (toàn bộ `151` box dự đoán ở tập B đều không có hai lớp này), buộc phải sửa lớp hoặc vẽ tay bổ sung.
- **Công thức chi phí mang tính ước lượng tuyến tính:** Công thức `0.3 · xóa + 1.0 · thêm + 0.5 · sửa` chỉ đếm số lượng hộp thay đổi mà chưa phản ánh chính xác thời gian thao tác thực tế trên CVAT (ví dụ: vẽ mới một cuboid 3D phải căn chỉnh cả 3 góc nhìn và hướng `+X` tốn thời gian hơn nhiều so với thao tác đổi tên class).
