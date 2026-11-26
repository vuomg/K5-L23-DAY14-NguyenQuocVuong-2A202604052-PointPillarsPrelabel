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
| `best_config.json` | 10 | 7 | 9 | 14.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.5. `min_points` giữ 0. Ba giá trị `min_points` (0, 5, 10) cho cùng chi phí 14.5 ở `score_thr=0.5`, nên sweep chọn giá trị đầu là 0. Lưới đã thử: `score_thr` 0.1–0.5 và `min_points` 0, 5, 10 (15 cấu hình).
- Kết quả sweep: chi phí giảm đều khi tăng `score_thr` (0.1: 24.5; 0.2: 24.5; 0.3: 22.3; 0.4: 17.0; 0.5: 14.5 ở `min_points=0`). `min_points` chỉ giảm thêm 0.3 đến 0.9 ở `score_thr` từ 0.1 đến 0.4 và không ảnh hưởng ở 0.5. Tăng `score_thr` làm số hộp xóa giảm từ 55 xuống 10, nhưng số hộp thêm tăng từ 3 lên 7.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```
  s01f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.1 (tốt nhất có thể 2.1)
  s02f22: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.6 (tốt nhất có thể 4.6)
  s03f12: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.8 (tốt nhất có thể 6.7)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Khi bỏ lần lượt từng frame, cả ba lần đều chọn lại đúng `score_thr=0.5, min_points=0`, nên cấu hình ổn định. Hai frame s01f33 và s02f22 đạt mức tốt nhất có thể; s03f12 kém 1.1 (7.8 so với 6.7). Tôi vẫn chọn cấu hình này vì nó giảm chi phí từ 24.5 xuống 14.5 và được chọn nhất quán. Giới hạn: `score_thr=0.5` là giá trị cao nhất trong lưới và chi phí còn đang giảm, nên tối ưu thật có thể nằm ngoài lưới; chỉ có 3 frame tune nên kết luận chưa chắc vững. Dự đoán ở mục 1 đúng về `score_thr` nhưng chỉ đúng một phần về `min_points`, vì tham số này gần như không tác dụng.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604052/compare/s01f33.jpg)

Ảnh s01f33: bên trái là cấu hình gốc (xóa 26, thêm 0, sửa 1, chi phí 8.3), bên phải là cấu hình đã tune (xóa 2, thêm 1, sửa 1, chi phí 2.1). Xanh lá là đúng, vàng cần sửa, đỏ thừa, xanh dương bị sót.

| Frame | Chi phí gốc | Chi phí `best_config.json` |
|---|---:|---:|
| s01f33 | 8.3 | 2.1 |
| s02f22 | 7.7 | 4.6 |
| s03f12 | 8.5 | 7.8 |
| Tổng | 24.5 | 14.5 |

- `scripts/pp_compare.py` báo giảm 41% công sửa trên tập A (24.5 xuống 14.5). Tham số đã đổi: `score_thr` 0.1 → 0.5.
- Dự đoán ở mục 1 đúng một phần. Đúng: tôi cho rằng hộp thừa là nguyên nhân chính và tăng `score_thr` sẽ giảm công sửa nhiều nhất. Số liệu xác nhận: số hộp xóa giảm từ 55 xuống 10 (tiết kiệm 13.5), và rủi ro tôi lường trước cũng xảy ra: số hộp phải thêm tăng từ 3 lên 7 (tốn thêm 4.0). Sai: tôi đoán `score_thr` tối ưu khoảng 0.3–0.4 nhưng sweep chọn 0.5, cao hơn khoảng dự đoán (ở 0.4 chi phí là 17.0, ở 0.3 là 22.3). Tôi cũng đoán `min_points` ≈ 5 sẽ giúp, nhưng tham số này gần như không tác dụng (chỉ giảm 0.3 đến 0.9, và không đổi ở `score_thr=0.5`). Tác dụng giảm mạnh nhất vẫn nằm ở frame s01f33 (8.3 xuống 2.1), còn s03f12 gần như không giảm (8.5 xuống 7.8) vì ở cấu hình gốc frame này chỉ cần xóa 10 hộp (3.0) nhưng phải sửa 7 hộp (3.5) và thêm 2 hộp (2.0), nên lọc hộp thừa không giải quyết được phần sửa và thêm.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604052/frames_B.txt --config d14_2A202604052/best_config.json --gt d14_2A202604052/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 42 | 21 | 32 | 49.6 |

Tổng 12 frame: nhãn đã sửa có 159 hộp, model dự đoán 180 hộp, khớp 138 hộp.

- Loại box tốn công sửa nhất ở tập B: thêm hộp bị sót. Phân rã chi phí theo công thức `0.3·xóa + 1.0·thêm + 0.5·sửa`: xóa 42 × 0.3 = 12.6, thêm 21 × 1.0 = 21.0, sửa 32 × 0.5 = 16.0. Thêm hộp chiếm khoảng 42% tổng chi phí dù chỉ có 21 hộp, nhiều hơn xóa 42 hộp. Điều này phù hợp với việc dùng `score_thr=0.5`: lọc mạnh giảm hộp thừa nhưng làm sót vật.
- Frame tốn công nhất: s04f24 (chi phí 8.6, thêm 6 hộp, sửa 4 hộp, xóa 2 hộp). Model dự đoán toàn bộ 25 hộp ở frame này là Car. Frame không tốn công: s04f51 (0.0, dự đoán khớp hoàn toàn nhãn đã sửa).

## 5. Giới hạn

- Chỉ có 3 frame để tune. Cấu hình chọn được cả ba lần trong leave-one-out, nhưng s03f12 vẫn kém mức tốt nhất có thể 1.1 (7.8 so với 6.7). Kết luận chưa chắc vững trên frame khác.
- `score_thr=0.5` là giá trị cao nhất trong lưới và chi phí còn đang giảm, nên cấu hình tối ưu thật có thể nằm ngoài lưới. Tôi chưa thử 0.6 trở lên, và khi lọc mạnh hơn thì số hộp sót (phải thêm) có thể tăng.
- Model được huấn luyện trên KITTI (LiDAR 64 tia, chỉ nhìn phía trước, 3 lớp), không có Truck và Bus. Nó chỉ đổi Car thành Truck hoặc Bus theo ngưỡng kích thước, nên các xe loại này (ví dụ xe ngắn hơn ngưỡng kích thước như minibus) có thể vẫn bị gán Car và tính vào số hộp phải sửa.
- Chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` là công thức, chưa phải thời gian sửa thật. Ngoài ra nhãn tham chiếu do chính tôi sửa trên CVAT nên có thể có sai sót chủ quan, đặc biệt ở vật thưa điểm.
