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

## `infer_batch32`

Ở baseline, mỗi lần gọi model xử lý 16 ảnh. Giả thuyết là batch lớn hơn có thể phân bổ chi phí cố định của mỗi batch cho nhiều ảnh hơn, với khả năng p95 của từng batch tăng. Để thử riêng giả thuyết này, quay về cấu hình baseline (`NUM_WORKERS=0`, train batch 16) rồi chỉ tăng `INFER_BATCH` từ `16` lên `32`. [Benchmark `infer_batch32`](../../results/s1/bench_infer_batch32.json)

| Chỉ số | Baseline | `infer_batch32` |
|---|---:|---:|
| Train throughput | 770,73 ảnh/s | 840,97 ảnh/s |
| Thời gian train một epoch | 12,97 s | 11,89 s |
| Loss trung bình của 20% bước cuối | 1,8838 | 1,8769 |
| Inference throughput | 1.874,57 ảnh/s | 2.489,58 ảnh/s |
| Inference p50 / p95 trên mỗi batch | 3,32 / 3,66 ms | 3,18 / 4,12 ms |
| Cold start inference | 0,190 s | 0,195 s |
| Tỉ lệ nhãn dự đoán khớp bản tham chiếu FP32 | 100% | 100% |

Inference throughput tăng **32,8% (1,33×)**, với p95 mỗi batch tăng **0,46 ms (+12,6%)**. Kết quả phù hợp với giả thuyết batch lớn xử lý được nhiều ảnh hơn mỗi giây. Benchmark đo p95 sau khi tensor đã ở trên GPU, nên nếu dùng batch 32 trong dịch vụ thật, cần tính thêm thời gian chờ gom batch. Train throughput đo được tăng 9,1%. Cấu hình train giống baseline, nên cần đo lặp lại để đánh giá mức dao động giữa các lượt. Lượt đo hợp lệ trên GPU, agreement đạt 100% và loss nằm dưới ngưỡng 2,1663 của grader.

## `infer_batch64`

Lượt batch 32 đã tăng throughput 32,8% so với baseline, với p95 mỗi batch tăng 0,46 ms. Giả thuyết cho lượt này là tăng batch thêm sẽ tiếp tục tăng ảnh/giây, với mức tăng p95 cần được đo để đánh giá đánh đổi. Từ cấu hình `infer_batch32`, chỉ tăng `INFER_BATCH` từ `32` lên `64`. Giữ `NUM_WORKERS=0` và train batch 16. [Benchmark `infer_batch64`](../../results/s1/bench_infer_batch64.json)

| Chỉ số | Baseline | `infer_batch32` | `infer_batch64` |
|---|---:|---:|---:|
| Train throughput | 770,73 ảnh/s | 840,97 ảnh/s | 848,39 ảnh/s |
| Thời gian train một epoch | 12,97 s | 11,89 s | 11,79 s |
| Loss trung bình của 20% bước cuối | 1,8838 | 1,8769 | 1,8611 |
| Inference throughput | 1.874,57 ảnh/s | 2.489,58 ảnh/s | 2.750,73 ảnh/s |
| Inference p50 / p95 trên mỗi batch | 3,32 / 3,66 ms | 3,18 / 4,12 ms | 4,52 / 4,54 ms |
| Cold start inference | 0,190 s | 0,195 s | 0,198 s |
| Tỉ lệ nhãn dự đoán khớp bản tham chiếu FP32 | 100% | 100% | 100% |

So với batch 32, batch 64 tăng inference throughput **10,5%** và tăng p95 mỗi batch **0,42 ms**. So với baseline, batch 64 đạt **1,47×** throughput và tăng p95 **0,88 ms**. Batch 64 xử lý thêm ảnh mỗi giây, với mức tăng throughput nhỏ hơn lần tăng từ 16 lên 32. Độ trễ đo được là thời gian chạy mỗi batch trên GPU. Dịch vụ thực tế còn có thời gian chờ gom ảnh. Cấu hình train giữ nguyên, nên số train giữa các lượt chỉ là số đo quan sát được. Lượt đo hợp lệ trên GPU, agreement đạt 100% và loss dưới ngưỡng 2,1663 của grader.
