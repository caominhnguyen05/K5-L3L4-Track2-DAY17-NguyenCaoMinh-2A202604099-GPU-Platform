# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

- Họ và tên: Nguyễn Cao Minh
- MSSV: 2A202604099
- Lớp: Track 2 - H202
- Email: 26ai.minhnc@vinuni.edu.vn
- Link repo bài nộp: https://github.com/caominhnguyen05/K5-L3L4-Track2-DAY17-NguyenCaoMinh-2A202604099-GPU-Platform
- Ngày học Day17 theo lịch lớp: 01/12/2026
- Môi trường S1 và laptop S2: S1 dùng Google Colab với GPU NVIDIA Tesla T4. S2 dùng laptop Windows 11 với Python 3.12.5 trong môi trường ảo `.venv`.
- Nguồn S1: Kết quả đo trực tiếp trên Tesla T4 trong Google Colab. [Môi trường Colab](../../results/env.json) · [Kiểm tra laptop](../../results/local.json)

## 2. Tóm tắt cách làm

Đã hoàn thành CP1–CP4. Mình đo và tối ưu pipeline GPU, kiểm tra các cách chạy song song trên laptop, rồi chia kiện hàng và so sánh hai policy autoscale. Kết quả S1 và S2 đã được xuất để dùng cho thiết kế ở CP5.

## 3. Kết quả và bằng chứng

### S1 — GPU

- Mốc ban đầu: [benchmark `baseline`](../../results/s1/bench_baseline.json) và [profile summary](../../results/s1/profile_baseline_summary.json). Trung vị mỗi bước train là 6,11 ms chờ batch và 16,72 ms chuyển dữ liệu cộng tính toán.
- Ba lượt thử: [`workers1`](../../results/s1/bench_workers1.json), [`infer_batch32`](../../results/s1/bench_infer_batch32.json) và [`infer_batch64`](../../results/s1/bench_infer_batch64.json). Cả ba lượt hợp lệ trên GPU và đạt agreement 100%. [STACK.md](../../submission/s1/STACK.md) · [OPTIMISE.md](../../submission/s1/OPTIMISE.md)
- Tag xuất: `infer_batch64`, đạt 2.750,73 ảnh/s, p95 4,54 ms mỗi batch và cold start 0,198 s. [s1.json](../../results/s1.json)

### S2 — Cụm worker

Dự đoán cho 8 worker được commit ở `849e0ce` trước khi đo. Sau khi sửa `spawn` và executors, matrix chạy đủ 12/12 ô. Scaling W1 đạt 3,45× với 8 process và cho `s ≈ 0,136` theo Amdahl. [Dự đoán](../../submission/s2/predictions.yaml) · [Matrix](../../results/s2/matrix.json) · [Scaling W1](../../results/s2/scale_w1_processes.json) · [FINDINGS.md](../../submission/s2/FINDINGS.md)

CP4 chia 6.000 kiện cho 4 worker, mỗi kiện xử lý đúng một lần và độ lệch tải 1,03×. Scale theo hàng đợi giảm p95 chờ từ 96 s xuống 2 s, với 365 worker-giây so với 177 của policy CPU. [Shard](../../results/s2/shard.json) · [Mô phỏng CPU](../../results/s2/autoscale_cpu_sim.json) · [Mô phỏng hàng đợi](../../results/s2/autoscale_queue_sim.json) · [s2.json](../../results/s2.json)

### S3 — Thiết kế scale

CP5 chưa có thiết kế và manifest.

## 4. Quyết định kỹ thuật

Chọn `infer_batch64` ở commit `c272e62` vì có throughput cao nhất trong các lượt đo. So với batch 32, throughput tăng 10,5% và p95 mỗi batch tăng 0,42 ms. p95 của benchmark được đo sau khi tensor đã lên GPU. Khi triển khai, cần tính thêm thời gian chờ gom batch. [So sánh các lượt thử](../../submission/s1/OPTIMISE.md)

## 5. Khó khăn và cách xử lý

Lượt `workers1` tăng throughput train 7,5% nhưng giảm throughput inference 27,9%. Mình giữ kết quả này để đối chiếu, rồi quay về `NUM_WORKERS=0` khi thử batch inference lớn hơn. Mức thay đổi của thời gian chờ batch vẫn cần profile riêng để xác nhận. [Kết quả `workers1`](../../results/s1/bench_workers1.json)

## 6. Tự đánh giá

`s1 report` hiển thị baseline và đủ ba lượt thử. Demo `spawn` chạy thành công, matrix đủ 12/12 ô, shard đạt yêu cầu và `status` xác nhận hoàn tất phần S2. CP5 chưa hoàn thành. Mình dùng ChatGPT/Codex để hiểu quy trình Colab, đọc kết quả đo, gợi ý thử nghiệm, hỗ trợ dự đoán và triển khai S2, và cập nhật tài liệu. Các số liệu được đối chiếu với JSON gốc từ benchmark và mô phỏng.

## 7. Tài liệu tham khảo

- Quy trình đo của lab và mã chuẩn bị dữ liệu CIFAR-10. [Hướng dẫn S1](../../docs/s1-gpu.md) · [Mã chuẩn bị dữ liệu](../../lab/s1/prepare_data.py)
- Tài liệu về runtime Colab và khả năng tương thích CUDA trên Turing. [Colab FAQ](https://research.google.com/colaboratory/faq.html?hl=en) · [NVIDIA Turing Compatibility Guide](https://docs.nvidia.com/cuda/turing-compatibility-guide/)
