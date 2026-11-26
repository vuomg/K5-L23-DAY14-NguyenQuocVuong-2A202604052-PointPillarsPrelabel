# Báo cáo Day 14 — Nguyễn Quốc Vương — 2A202604052

- Mã học viên dùng với `--student`: `2A202604052`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` (từ 0.1 lên khoảng 0.3–0.4) và tăng `min_points` (từ 0 lên khoảng 5).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Cấu hình gốc dùng `score_thr=0.1` và `min_points=0` nên model giữ gần như mọi hộp. Trên ảnh BEV và ảnh camera của s01f33, có nhiều hộp Car (màu đỏ) nằm trên dải cây xanh và khu để xe đạp ven đường, nơi không có xe thật. Theo số đo sau khi tôi sửa tay tập A, model dự đoán 87 hộp trong khi nhãn của tôi chỉ có 35 hộp. Cần xóa 55 hộp, thêm 3 hộp, sửa 10 hộp, chi phí 24.5, trong đó xóa chiếm 16.5. Vì vậy tôi cho rằng box thừa là nguyên nhân chính và lọc theo độ tin cậy và số điểm sẽ giảm công sửa nhiều nhất. Rủi ro tôi dự đoán: Pedestrian và Cyclist thưa điểm có thể bị lọc nhầm, và mỗi vật bị lọc nhầm tốn 1.0 để thêm lại.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 55 | 3 | 10 | 24.5 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604052/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604052/frames_B.txt --config d14_2A202604052/best_config.json --gt d14_2A202604052/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
