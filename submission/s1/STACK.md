# S1 · Môi trường GPU

Baseline chạy trên Google Colab, với Linux `6.6.159+`, Python `3.13.16` và 2 vCPU. Kết quả kiểm tra môi trường ghi `cuda_available: true`. [Kết quả môi trường](../../results/env.json)

| Tầng | Thành phần trong lần đo | Vai trò |
|---|---|---|
| Phần cứng | NVIDIA Tesla T4, `15360 MiB` VRAM, compute capability 7.5 (`sm_75`) | Chạy các phép tính GPU và lưu tensor trong VRAM. |
| Driver | NVIDIA `580.82.07` | Cho phép hệ điều hành và các thư viện CUDA giao tiếp với GPU. |
| Thư viện | CUDA `13.0` theo `torch_cuda`, cuDNN `9.28.0` (`92800` trong JSON) | CUDA cung cấp API để quản lý bộ nhớ và chạy kernel. cuDNN cung cấp các phép toán tối ưu cho mạng nơ-ron, trong đó có convolution. |
| Framework | PyTorch `2.14.1+cu130` | Điều phối tensor, forward, backward và cập nhật mô hình trong pipeline. |

### Wheel PyTorch yêu cầu driver mới hơn driver đang cài

Lỗi xảy ra ở chỗ CUDA runtime giao tiếp với driver, thường lúc khởi tạo CUDA. NVIDIA gọi lỗi này là `cudaErrorInsufficientDriver`. PyTorch có thể báo driver NVIDIA quá cũ hoặc không khởi tạo được CUDA. Cần đối chiếu phiên bản driver với yêu cầu của bản CUDA mà wheel sử dụng. [CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__TYPES.html)

### Image chỉ có kernel build cho `sm_90`

`sm_90` nhắm tới GPU Hopper, còn Tesla T4 dùng Turing (`sm_75`). Nếu image chỉ chứa mã `sm_90` và thiếu mã tương thích với T4, thao tác chạy kernel sẽ thất bại với lỗi như `cudaErrorNoKernelImageForDevice`. Bản build cho T4 cần chứa cubin `sm_75` hoặc PTX mà driver có thể biên dịch cho Turing. [Kiến trúc được nvcc hỗ trợ](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/) · [Hướng dẫn tương thích Turing](https://docs.nvidia.com/cuda/turing-compatibility-guide/)
