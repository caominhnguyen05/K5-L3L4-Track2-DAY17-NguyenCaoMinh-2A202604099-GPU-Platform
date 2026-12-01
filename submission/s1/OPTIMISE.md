# S1 · Baseline và các lượt tối ưu

## `baseline`

Đo trên Tesla T4 với ảnh đầu vào 64 × 64, train batch 16, inference batch 16 và `NUM_WORKERS=0`. Benchmark ghi `valid: true` và cả hai phần đều chạy trên `cuda`. Mã SHA-256 rút gọn của `pipeline.py` là `39106c29a962b173`, khớp trường `pipeline_sha` trong JSON. [Benchmark baseline](../../results/s1/bench_baseline.json)

| Chỉ số | Baseline |
|---|---:|
| Train throughput | 770,73 ảnh/s |
| Thời gian train một epoch | 12,97 s |
| Loss trung bình của 20% bước cuối | 1,8838 |
| Inference throughput | 1.874,57 ảnh/s |
| Inference p50 / p95 trên mỗi batch | 3,32 / 3,66 ms |
| Cold start inference | 0,190 s |
| Tỉ lệ nhãn dự đoán khớp bản tham chiếu FP32 | 100% |

### Quan sát trước khi sửa

Trung vị mỗi bước train là **6,11 ms chờ batch** và **16,72 ms chuyển dữ liệu và tính toán**. Nhóm thứ hai mất khoảng 2,7 lần thời gian chờ batch. Trường `compute_ms` bao gồm chuyển tensor lên GPU, forward, backward, bước optimizer và đồng bộ GPU. Profile summary cho phép so hai nhóm thời gian, còn việc tách riêng chi phí truyền dữ liệu và tính toán cần xem chi tiết từng thao tác. [Profile summary](../../results/s1/profile_baseline_summary.json)

Với `NUM_WORKERS=0`, tiến trình train cũng chuẩn bị batch kế tiếp. Có thể kiểm tra phần thời gian chờ bằng cách chỉ tăng `NUM_WORKERS` lên 1 rồi đo lại. So thời gian chờ batch và throughput để xem chi phí của worker phụ có được bù bởi việc chuẩn bị dữ liệu song song hay không.

## `workers1`

Giả thuyết từ baseline: một worker phụ có thể chuẩn bị batch tiếp theo trong lúc GPU xử lý batch hiện tại. Lượt này chỉ đổi `NUM_WORKERS` từ `0` lên `1`. Cả DataLoader train và inference dùng giá trị này. Cả hai batch size vẫn là 16. [Benchmark `workers1`](../../results/s1/bench_workers1.json)

| Chỉ số | Baseline | `workers1` |
|---|---:|---:|
| Train throughput | 770,73 ảnh/s | 828,58 ảnh/s |
| Thời gian train một epoch | 12,97 s | 12,07 s |
| Loss trung bình của 20% bước cuối | 1,8838 | 1,9226 |
| Inference throughput | 1.874,57 ảnh/s | 1.352,35 ảnh/s |
| Inference p50 / p95 trên mỗi batch | 3,32 / 3,66 ms | 5,39 / 10,95 ms |
| Cold start inference | 0,190 s | 0,308 s |
| Tỉ lệ nhãn dự đoán khớp bản tham chiếu FP32 | 100% | 100% |

Train throughput tăng **7,5%**. Inference throughput giảm **27,9%** và p95 tăng khoảng **3 lần**, nên thay đổi này không có lợi cho inference trong lượt đo. Loss vẫn dưới ngưỡng **2,1663** của grader. Benchmark cho thấy train nhanh hơn, nhưng cần profile riêng cho `workers1` để xác định thời gian chờ batch thay đổi bao nhiêu. Vì p95 được đo sau khi tensor đã ở trên GPU, mức tăng p95 cần được xem xét riêng với chi phí chuẩn bị batch.
