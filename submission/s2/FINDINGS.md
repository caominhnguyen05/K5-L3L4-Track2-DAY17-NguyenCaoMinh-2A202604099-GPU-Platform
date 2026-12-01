# S2 · Kết quả CP3–CP4

## Dự đoán và đo với 8 worker

Dự đoán được lưu ở commit `849e0ce` trước lần đo đầu tiên. Speed-up bằng thời gian tuần tự chia cho thời gian của chế độ tương ứng. Lượt cuối chạy đủ 12/12 ô. [Dự đoán ban đầu](predictions.yaml) · [Kết quả matrix](../../results/s2/matrix.json)

| Workload | Tuần tự | Threads dự đoán → đo | Processes dự đoán → đo | Async dự đoán → đo |
|---|---:|---:|---:|---:|
| W1 · Tính toán Python | 2,196 s | 0,95× → 1,03× | 3,00× → 2,93× | 1,00× → 1,02× |
| W2 · SHA-256 | 1,803 s | 4,00× → 7,59× | 3,20× → 2,87× | 1,00× → 1,00× |
| W3 · Gọi server cục bộ | 7,046 s | 7,50× → 8,61× | 5,50× → 5,39× | 7,70× → 8,72× |

- **W1:** Processes gần dự đoán nhất vì nhiều tiến trình có thể chạy vòng lặp Python trên nhiều lõi. Threads đo được 1,03× thay vì 0,95×. Cả hai giá trị đều sát 1× và một lượt đo chưa đủ để kết luận có lợi ích từ threads. Async cũng sát 1× vì harness gọi trực tiếp hàm CPU trong coroutine.
- **W2:** Threads đạt 7,59×, cao hơn dự đoán 4,00×. `hashlib` nhả GIL khi băm từng khối 1 MiB và các tác vụ băm có thể chạy đồng thời. Processes chỉ đạt 2,87×. Harness tính cả thời gian tạo pool và chuyển task giữa các tiến trình, nên các chi phí này có thể làm giảm lợi ích trong lượt đo ngắn. Async băm lần lượt trong event loop và đạt sát 1×.
- **W3:** Threads và async đều vượt dự đoán, với thời gian tổng lần lượt là 0,818 s và 0,808 s. Cả hai chồng được thời gian chờ nhiều socket. Mức 8× giả định chi phí mỗi yêu cầu giống nhau ở cả lượt tuần tự và lượt đồng thời. Tỉ lệ đo thực tế còn phụ thuộc vào chi phí kết nối và cách lên lịch của từng lượt. Chênh lệch khoảng 10 ms giữa threads và async trong một lần đo chưa đủ để kết luận async luôn nhanh hơn. Processes đạt 5,39×, gần dự đoán 5,50×, và phép đo tính cả thời gian khởi động pool.

## Sửa lỗi `spawn` và async

Lần đầu có 8/12 ô chạy được. Cả ba ô processes lỗi vì `lambda` cục bộ không thể pickle, còn W3 async báo `NotImplementedError`. Demo `spawn` cũng lỗi vì process con nhập lại module và tạo pool ngay khi import. Sau khi đưa phần chạy demo vào `if __name__ == "__main__"`, demo in `[0, 1, 4, 9, 16, 25, 36, 49]`. Process pool dùng `spawn` và gọi hàm cấp module để có thể pickle. Async dùng semaphore để giới hạn số task đang chạy và trả kết quả theo thứ tự đầu vào. [Demo spawn](../../lab/s2/demo_spawn.py) · [Executors](../../lab/s2/executors.py)

## Scaling W1 và định luật Amdahl

Thí nghiệm scaling lấy **1 process** làm mốc, với thời gian gồm cả khởi động process pool. Hiệu suất là `S(n)/n`. [Kết quả scaling](../../results/s2/scale_w1_processes.json)

| Processes | Thời gian | Speed-up so với 1 process | Hiệu suất |
|---:|---:|---:|---:|
| 1 | 2,642 s | 1,00× | 100,0% |
| 2 | 1,369 s | 1,93× | 96,5% |
| 4 | 0,874 s | 3,02× | 75,6% |
| 8 | 0,766 s | 3,45× | 43,1% |

Fit bình phương sai số nhỏ nhất trên tỉ lệ thời gian `T(n)/T(1) = s + (1 − s)/n` tại 2, 4 và 8 process cho **`s ≈ 0,136`**. Theo mô hình, khoảng **13,6% thời gian** hành xử như phần không song song được trong phép đo, gồm chi phí như khởi động và điều phối. Mô hình dự đoán 4,10× ở 8 process, trong khi số đo là 3,45×, nên `s` chỉ là ước lượng gộp. Tăng từ 4 lên 8 process tiết kiệm khoảng 0,108 s và hiệu suất giảm từ 75,6% xuống 43,1%.

## CP4 · Chia kiện hàng cho 4 process

Starter chia theo mã kho, dồn các kiện của cùng kho vào một nhóm lớn. Ngoài ra, giá trị `hash()` của chuỗi có thể khác giữa các process Python. Trong lượt đo starter, chỉ 832 kiện được xử lý đúng một lần, 3.102 kiện bị trùng và 2.066 kiện bị thiếu. Lượt này có độ lệch tải 2,26× và số liệu có thể dao động giữa các lần chạy starter.

Dùng toàn bộ mã kiện để phân tán tải của kho lớn. Băm BLAKE2b rồi lấy phần dư theo số worker để mọi process tính cùng một rank cho cùng một kiện. Kết quả sau khi sửa là **6.000/6.000 kiện đúng một lần**, với 4 worker lần lượt xử lý **1.525, 1.447, 1.481 và 1.547** kiện. Worker bận nhất xử lý `1.547 / 1.500 ≈ 1,03×` mức tải trung bình, đạt ngưỡng ≤ 1,25×. [Code chia kiện](../../lab/s2/shard.py) · [Kết quả shard](../../results/s2/shard.json)

## CP4 · So sánh autoscale theo CPU và theo hàng đợi

Hai policy nhận cùng trace seed `1375`, phục vụ cùng 1.392 yêu cầu và dùng cold start **0,198 s** từ kết quả S1. Trong mô phỏng, một worker Ready phục vụ tối đa 8 yêu cầu/giây và dùng khoảng 15% CPU khi phục vụ hết công suất. [Nguồn cold start](../../results/s1.json) · [Mô phỏng CPU](../../results/s2/autoscale_cpu_sim.json) · [Mô phỏng hàng đợi](../../results/s2/autoscale_queue_sim.json)

| Chỉ số | Theo CPU | Theo hàng đợi |
|---|---:|---:|
| p95 thời gian chờ | 96 s | 2 s |
| Tỉ lệ chờ quá 2 s | 90,73% | 1,44% |
| Hàng đợi lớn nhất | 797 yêu cầu | 89 yêu cầu |
| Số worker Ready cao nhất | 1 | 8 |
| Worker-giây | 177 | 365 |
| Tổng giây chờ vượt SLO | 62.321 | 20 |
| Chi phí theo công thức lab | 12.641,2 | 369,0 |

Policy CPU có mục tiêu 60% và giữ 1 worker suốt lượt đo. Ngay khi hàng đợi lên 797 yêu cầu, CPU chỉ báo 15%. Policy hàng đợi nhìn lượng việc đang chờ và tốc độ tăng của hàng đợi để ước lượng số worker cần. Worker đang khởi động được tính vào số đã yêu cầu và bắt đầu phục vụ sau khi Ready. Khi hết việc chờ, policy đợi hàng đợi trống liên tục trong ít nhất hai chu kỳ quyết định hoặc một cold start, lấy khoảng dài hơn, rồi giảm từng worker. [Policy hàng đợi](../../lab/s2/policy.py)

Policy hàng đợi dùng thêm **188 worker-giây**, nhưng giảm **97,1% tổng chi phí mô phỏng**. Công thức lab là worker-giây cộng `0,2 × tổng giây chờ vượt SLO 2 s`. Đây là thước đo của mô phỏng, dùng để cân bằng chi phí duy trì worker với ảnh hưởng của việc để yêu cầu chờ.

Kiểm tra bổ sung trên 30 seed khác tại mỗi mức cold start 0,198 s, 10 s, 25 s và 40 s cho thấy policy hàng đợi có chi phí thấp hơn policy CPU trong cả 120 lượt so sánh, với cùng số yêu cầu được phục vụ. Sáu kịch bản công khai của grader đều đạt ngưỡng chi phí ≤ 1,25× tham chiếu. Seed ẩn sẽ được kiểm khi chấm. [Kết quả S2 tổng hợp](../../results/s2.json)
