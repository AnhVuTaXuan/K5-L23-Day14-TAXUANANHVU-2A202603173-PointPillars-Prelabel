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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_173/compare/s02f46.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_173/frames_B.txt --config d14_173/best_config.json --gt d14_173/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
