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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
