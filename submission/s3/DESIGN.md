# LogiX-VN · Trả nhãn phân loại trước nhịp gạt của băng chuyền

## 1. Ứng dụng và tải

Mỗi lần camera chụp một kiện, trạm gửi một ảnh kèm mã trạm, mã kiện và mã lần chụp. Bộ điều khiển cần một nhãn hợp lệ trước hạn 200 ms tính từ lúc gửi. Nếu hết hạn hoặc nhận lỗi, trạm chuyển kiện sang làn kiểm tra và bỏ qua kết quả đến muộn. SLO là p95 đầu-cuối ≤ 200 ms. Theo dõi thêm tỉ lệ kiện nhận nhãn đúng hạn trên **toàn bộ** yêu cầu để timeout và chuyển làn vẫn hiện trên dashboard.

Mở rộng từ 1 lên 100 trạm. Giả định mỗi trạm gửi trung bình 2 ảnh/s trong ngày và đạt 10 ảnh/s khi nhiều băng chuyền nhập hàng cùng lúc. Toàn hệ thống có tải trung bình 200 RPS, đỉnh 1.000 RPS và tỉ lệ đỉnh/trung bình bằng 5. Để tính chi phí, giả định 2 giờ/ngày ở đỉnh và 22 giờ còn lại trung bình khoảng 127,27 RPS. Sản lượng tương ứng là 17,28 triệu ảnh/ngày. Cần đối chiếu giả định bằng bộ đếm ảnh theo trạm và theo ca.

## 2. Nút thắt và bằng chứng

API dùng CPU để kiểm tra, giải mã, chuẩn hóa kích thước và đóng gói ảnh; phần chờ nhãn dùng IO bất đồng bộ. Tầng phân loại gom ảnh và chạy model trên GPU. S1 đo trên T4 với batch 64 đạt **2.750,73 ảnh/s**, p95 mỗi batch **4,54 ms**, cold start **0,198 s**. Với batch 16, baseline đạt **1.874,57 ảnh/s**. Các batch lab đã có dữ liệu sẵn. Nếu một worker đợi đủ 64 ảnh ở tải 100 ảnh/s thì riêng việc chờ 63 ảnh tiếp theo mất khoảng 630 ms. Vì vậy thiết kế đặt batch tối đa 16 và đợi tối đa 8 ms từ ảnh đầu rồi chạy cả batch nhỏ. [S1 export](../../results/s1.json) · [Baseline batch 16](../../results/s1/bench_baseline.json)

CP4 cho p95 chờ **96 s** khi scale theo CPU và **2 s** khi scale theo hàng đợi trong cùng mô phỏng IO. Đây là bằng chứng để chọn tín hiệu hàng đợi cho việc cấp thêm consumer. Mục tiêu 200 ms của dịch vụ cần được kiểm chứng riêng trên đường đi thực tế. [S2 export](../../results/s2.json)

## 3. Sizing tại 1.000 RPS

Cả hai tầng đều nhận 100% yêu cầu hợp lệ. Đặt mức sử dụng mục tiêu 70%. Giả định API đạt 400 RPS/replica; GPU đạt 650 RPS/replica khi phục vụ batch nhỏ, tương đương khoảng 35% throughput baseline batch 16. Hai con số này là ngân sách thiết kế để kiểm tra bằng load test. Little dùng **thời gian trung bình** của từng công đoạn trong trạng thái ổn định.

| Tầng | Replica tối thiểu | Replica lúc đỉnh | Công việc trung bình đang xử lý | Lượng việc đến trong cold start |
|---|---:|---:|---:|---:|
| API/tiền xử lý | 2 | ⌈1.000/(400 × 0,7)⌉ = **4** | 1.000 × 0,010 s = **10** ở công đoạn tiền xử lý | 1.000 × 5 s = **5.000 ảnh** |
| GPU/queue | 2 | ⌈1.000/(650 × 0,7)⌉ = **3** | 1.000 × 0,025 s = **25** ở công đoạn chờ và phân loại | 1.000 × 30 s = **30.000 ảnh** |

Giả định pod API khởi động 5 s và pod GPU mất 30 s trên node đã có driver, image và weights trong cache. Thời gian 0,198 s của S1 chỉ đo khởi tạo model và batch đầu trong môi trường benchmark. Lượng đến trong cold start gồm cả phần các replica Ready đang xử lý. Nếu ngay lúc đỉnh chỉ còn 1 GPU, mức thiếu năng lực ước tính là 1.000 − 650 = 350 ảnh/s. Trong 30 s có thể thiếu năng lực cho 10.500 ảnh; cơ chế hết hạn chuyển các kiện trễ sang làn kiểm tra. Khi có 3 GPU và mất một node, 2 GPU còn lại chịu 500 ảnh/s mỗi GPU, dưới giả định 650 nhưng trên mục tiêu 455. Nếu năng lực thực chỉ đạt 400 ảnh/s/GPU, sizing đỉnh tăng lên 4 GPU. [Số liệu thiết kế](design.yaml)

## 4. Kiến trúc và tín hiệu scale

```mermaid
flowchart LR
    C[Camera và bộ gạt] --> A[API CPU: kiểm tra và chuẩn hóa ảnh]
    A --> Q[Hàng đợi có deadline]
    Q --> G[Worker GPU: gom batch và phân loại]
    G --> R[Kênh trả nhãn theo mã lần chụp]
    R --> A
    A -->|Nhãn đúng hạn| C
    C -->|Hết 200 ms hoặc lỗi| M[Làn kiểm tra]
```

API Deployment scale theo CPU của phần giải mã và duy trì kết nối trả lời bất đồng bộ. Hàng đợi và kênh trả nhãn dùng broker có replica và xác nhận giao nhận. Worker kiểm tra deadline trước khi chạy model. Trạm chỉ tác động bộ gạt một lần cho mỗi cặp mã kiện và mã lần chụp.

HPA của GPU lấy mức lớn hơn giữa hai đề xuất: 12 ảnh đang chờ trên một replica, hoặc 455 ảnh đến/giây trên một replica. 12 ảnh ở tốc độ 455 ảnh/s tương đương khoảng 26 ms công việc. Cho phép tăng tới 4 replica và giữ cửa sổ ổn định 300 s trước khi thu hẹp. Trước ca cao điểm, nâng mức tối thiểu lên 3 cho tới khi qua đỉnh và kiểm tra node có GPU trống. HPA phản ứng theo chu kỳ, còn deadline từng kiện được thực thi ngay tại trạm.

Ngân sách thử nghiệm đầu-cuối gồm 60 ms truyền ảnh, 25 ms tiếp nhận, 70 ms chờ và phân loại, 45 ms trả kết quả và ra quyết định. Đo p95 tại trạm dưới tải 200 và 1.000 RPS, gồm cả lúc ngắt một node, đồng thời ghi số kiện chuyển làn. Cộng các ngân sách chỉ giúp phân bổ trách nhiệm; phép đo đầu-cuối mới xác nhận SLO.

## 5. GPU và khả năng chịu lỗi

Mỗi worker dùng riêng một T4 để tái sử dụng bằng chứng S1 và hạn chế dao động độ trễ. Hai replica tối thiểu nằm trên hai node khác nhau nhờ pod anti-affinity. Khi một node hỏng, worker còn lại tiếp tục nhận kiện. Ưu tiên pool GPU riêng cho băng chuyền; quota triển khai dự kiến 5 GPU gồm tối đa 4 worker và 1 chỗ cho rolling update. Team huấn luyện dùng pool hoặc quota riêng. Kéo image trên node mới và cấp thêm VM có thể lâu hơn 30 s, nên cần làm nóng năng lực trước ca.

## 6. Manifest cho tầng GPU

- Deployment yêu cầu một GPU nguyên, tách các replica theo hostname và có PodDisruptionBudget. Worker chỉ bắt đầu đọc queue và cho `/ready` trả HTTP 200 sau khi nạp đúng weights, chạy ảnh warmup đạt kiểm tra và kết nối được broker. Khi shutdown, dừng nhận việc mới và xác nhận các kết quả đã phát. [Deployment và PDB](manifests/classifier.yaml)
- HPA đọc hai metric tổng của **riêng hàng đợi phân loại** qua external metrics adapter. Cụm cần node T4 có device plugin, secret `logix-queue`, broker và adapter xuất các metric đúng tên. Image `registry.example.com/logix/classifier:resnet18-v1` là định danh minh họa cho ứng dụng trong thiết kế. Khi triển khai cần thay bằng image thực thi giao ước trên. [Autoscaler](manifests/autoscaler.yaml) · [Kubernetes external metrics](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)

## 7. Sự cố và phản ứng

| Sự cố | Dấu hiệu theo dõi | Phản ứng |
|---|---|---|
| Camera gửi ảnh lỗi liên tiếp | Tỉ lệ lỗi giải mã tăng riêng ở một trạm | Bỏ ảnh lỗi trước queue, trả lỗi, chuyển kiện sang làn kiểm tra và cảnh báo bảo trì. |
| Node GPU mất khi đang xử lý kiện | Ready giảm, broker còn việc chưa ack | Giao lại khi còn hạn; dùng mã lần chụp để chống gạt hai lần. Nếu quá hạn, trạm chuyển làn. |
| Burst làm hàng đợi già đi | Tuổi yêu cầu cũ nhất và tỉ lệ trễ theo trạm tăng | Tăng worker, bỏ việc đã hết hạn, chuyển các kiện bị ảnh hưởng sang làn kiểm tra. |
| Rollout đưa vào model lỗi | Warmup sai nhãn kiểm tra hoặc readiness thất bại | Dừng rollout, giữ phiên bản đang Ready và rollback. |

## 8. Chi phí và phương án rẻ hơn

Dùng giá niêm yết T4 on-demand **0,35 USD/GPU-giờ** tại Iowa làm mốc so sánh. Vị trí vận hành thực tế cần gần các trạm để đạt ngân sách mạng và phải định giá lại theo vùng. Giá GPU tách khỏi VM và mạng. [Bảng giá Google Cloud](https://cloud.google.com/products/compute/gpus-pricing?hl=en)

| Kịch bản | GPU-giờ/ngày | USD/ngày riêng GPU |
|---|---:|---:|
| Hai GPU cả ngày | 48 | 16,80 |
| Ba GPU ở mức đỉnh cả ngày | 72 | 25,20 |
| Ngày thiết kế, 22 giờ × 2 GPU + 2 giờ × 3 GPU | 50 | 17,50 |

Với 17.280.000 request/ngày, phần GPU là **0,001013 USD/1.000 request**. Dự trù thêm **36 USD/ngày** cho VM, CPU, broker, mạng và lưu trữ (giả định ngân sách, cần báo giá theo kích thước ảnh thực tế). Tổng 53,50 USD/ngày, tức **0,003096 USD/1.000 request**. Phép tính giả định thời gian node GPU được tính tiền khớp thời gian sử dụng; mỗi giờ bổ sung để làm nóng hoặc giữ node trống cộng ít nhất 0,35 USD riêng GPU.

Phương án rẻ hơn dùng một GPU ngoài đỉnh và ba GPU trong giờ đỉnh: 28 GPU-giờ/ngày, tiết kiệm **7,70 USD/ngày** riêng GPU. Nếu node duy nhất hỏng ngoài đỉnh, mọi kiện phải chuyển làn cho đến khi có worker Ready. Yêu cầu tiếp tục phân loại sau lỗi một node là lý do chọn hai GPU tối thiểu.
