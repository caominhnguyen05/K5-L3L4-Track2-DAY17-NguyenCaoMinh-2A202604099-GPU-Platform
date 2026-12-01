# S2 · Kết quả CP3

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
