# Báo cáo Day 14 — Tạ Xuân Anh Vũ — 2A202603173

- Mã học viên dùng với `--student`: `173`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` lên khoảng `0.3` đến `0.4` kết hợp đặt `min_points = 5`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi quan sát ảnh BEV tập A (`d14_173/png_A/`) và trực tiếp sửa nhãn trên CVAT, tôi nhận thấy số lượng box thừa (false positives) chiếm ưu thế rõ rệt so với box bị sót. Nhiều box có độ tin cậy thấp và số điểm LiDAR thưa thớt bị gán nhầm vào lùm cây, vỉa hè và chướng ngại vật ven đường. Vì công xóa mỗi box thừa tốn 0.3 điểm chi phí, việc tăng ngưỡng lọc `score_thr` lên 0.3–0.4 cùng `min_points = 5` sẽ giúp tự động loại bỏ phần lớn các box thừa này ngay từ đầu mà ít nguy cơ làm mất xe thật, qua đó giảm tổng chi phí sửa nhiều nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 74 | 6 | 7 | 31.7 |
| `best_config.json` | 8 | 10 | 5 | 14.9 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5`
- Kết quả leave-one-out: Cả 3 cấu hình kiểm tra bỏ một frame (leave-one-out) đều chọn cấu hình có `score_thr = 0.5`. Cụ thể: bỏ `s02f46` chọn `score_thr=0.5`; bỏ `s04f38` chọn `score_thr=0.5`; bỏ `s05f33` chọn `score_thr=0.5`.
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình rất ổn định trên cả 3 frame tập A. Trên từng frame riêng lẻ, chi phí sửa đều giảm mạnh: frame `s02f46` giảm từ 11.7 xuống 3.7; frame `s04f38` giảm từ 5.4 xuống 3.5; frame `s05f33` giảm từ 14.6 xuống 7.7. Không có hiện tượng overfit lên một frame cụ thể nào mà làm tăng chi phí ở frame khác, do đó tôi chọn cấu hình này làm cấu hình chuẩn cho tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_173/compare/s02f46.jpg)

- `scripts/pp_compare.py` báo giảm 53% công sửa trên tập A (tổng chi phí giảm từ 31.7 xuống 14.9).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 hoàn toàn đúng. Mô hình ban đầu tạo ra rất nhiều box thừa (74 box). Khi tăng `score_thr` từ 0.1 lên 0.5, số box thừa cần xóa giảm mạnh từ 74 xuống còn 8 (giảm 66 box thừa), trong khi số box cần thêm chỉ tăng nhẹ từ 6 lên 10 (tăng 4 box sót). Vì tiết kiệm được công xóa 66 box thừa (tiết kiệm `66 × 0.3 = 19.8` điểm) vượt trội hơn hẳn so với việc phải thêm 4 box sót (`4 × 1.0 = 4.0` điểm), tổng chi phí sửa đã giảm ngoạn mục 53%.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_173/frames_B.txt --config d14_173/best_config.json --gt d14_173/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 42 | 45 | 37 | 76.1 |

- Loại box tốn công sửa nhất ở tập B: Thêm box bị sót (thêm 45 box sót, tốn `45 × 1.0 = 45.0` điểm chi phí, chiếm 59.1% tổng chi phí sửa 76.1). Điều này phản ánh đặc tính của mô hình PointPillars KITTI khi sang dữ liệu VF: việc tăng `score_thr` lên 0.5 đã lọc sạch phần lớn box thừa nhưng sẽ làm sót những xe ở khoảng cách xa (>30m), điểm LiDAR thưa thớt, hoặc các đối tượng người đi bộ / xe đạp.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Quy mô tập tune quá nhỏ**: Tập A chỉ gồm 3 frame nên việc tinh chỉnh tham số (sweep) có thể chưa bao quát hết mọi tình huống giao thông đa dạng trong 12 frame tập B.
  2. **Model huấn luyện trên KITTI**: PointPillars nguyên bản học trên KITTI (LiDAR 64 tia phía trước, chỉ nhận diện Car, Pedestrian, Cyclist) nên khi áp dụng vào xe VinFast (LiDAR 360°) dễ sót các đối tượng như Truck, Bus hoặc phải dựa vào luật kích thước để phân loại lại.
  3. **Công thức chi phí là xấp xỉ**: Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` là quy ước đại diện theo trọng số giả định, chưa phản ánh chính xác 100% thời gian thao tác chuột và phím thực tế của con người trên giao diện 3D.
