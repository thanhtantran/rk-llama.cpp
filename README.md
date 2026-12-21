

# rk-llama.cpp

Chạy các mô hình LLM trên **Rockchip RK3588 NPU** bằng RKNN Runtime.

Đây là bản fork của [invisiofficial/rk-llama.cpp](https://github.com/invisiofficial/rk-llama.cpp), được phát triển để hỗ trợ chạy suy luận mô hình ngôn ngữ lớn (LLM) trên các thiết bị sử dụng SoC Rockchip RK3588, chẳng hạn như:

- Orange Pi 5 / Orange Pi 5 Plus
- Radxa ROCK 5
- Các thiết bị khác sử dụng Rockchip RK3588 / RK3588S

## 1. Yêu cầu hệ thống

### Phần cứng

- SoC Rockchip RK3588 hoặc RK3588S.
- RAM đủ để chứa mô hình và các thành phần cần thiết.
- Hệ điều hành Linux chạy trên thiết bị.

### Hệ điều hành và kernel

Khuyến nghị sử dụng Linux với Rockchip vendor kernel, ví dụ:

- Armbian với kernel Rockchip 5.10.
- Armbian với kernel Rockchip 6.1.

Kiểm tra phiên bản driver NPU:

```bash
cat /sys/kernel/debug/rknpu/version
```

Driver NPU nên sử dụng phiên bản **v0.9.6 trở lên**.

Nếu không tìm thấy file trên, hãy kiểm tra xem debugfs đã được mount hay chưa và kernel có hỗ trợ Rockchip NPU driver hay không.

### Cài đặt các gói cần thiết

```bash
sudo apt update
sudo apt install -y git cmake build-essential libcurl4-openssl-dev
```

## 2. Cài đặt RKNN Runtime

Cần cài đặt hai thư viện runtime của Rockchip:

- **RKLLM Runtime:** cung cấp khả năng chạy các mô hình ngôn ngữ lớn.
- **RKNN Runtime:** cung cấp giao tiếp với Rockchip NPU.

Clone các repository chính thức:

```bash
git clone https://github.com/airockchip/rknn-llm.git
git clone https://github.com/airockchip/rknn-toolkit2.git
```

### Cài đặt RKLLM Runtime

Sao chép thư viện runtime:

```bash
sudo cp rknn-llm/rkllm-runtime/Linux/librkllm_api/aarch64/librkllmrt.so /usr/lib/
```

### Cài đặt RKNN Runtime

Sao chép thư viện runtime:

```bash
sudo cp rknn-toolkit2/rknpu2/runtime/Linux/librknn_api/aarch64/librknnrt.so /usr/lib/
```

Sao chép các header file:

```bash
sudo cp rknn-toolkit2/rknpu2/runtime/Linux/librknn_api/include/*.h /usr/include/
```

Cập nhật dynamic linker cache:

```bash
sudo ldconfig
```

> **Lưu ý:** Cấu trúc thư mục của các repository Rockchip có thể thay đổi theo phiên bản. Nếu không tìm thấy file, hãy kiểm tra lại vị trí `librkllmrt.so`, `librknnrt.so` và các header file trong repository đã clone.

## 3. Clone repository

Clone bản fork này và chuyển sang branch `rknpu2`:

```bash
git clone -b rknpu2 https://github.com/thanhtantran/rk-llama.cpp.git
cd rk-llama.cpp
```

## 4. Build

Tạo thư mục build và cấu hình CMake với hỗ trợ Rockchip NPU:

```bash
cmake -B build-npu -DGGML_RKNPU2=ON
```

Biên dịch:

```bash
cmake --build build-npu --config Release -j$(nproc)
```

Sau khi build thành công, chương trình `llama-cli` sẽ nằm tại:

```text
build-npu/bin/llama-cli
```

### Tùy chọn build

Nếu muốn tối ưu thêm cho CPU của thiết bị đang build, có thể bật native CPU optimization:

```bash
cmake -B build-npu -DGGML_RKNPU2=ON -DGGML_NATIVE=ON
cmake --build build-npu --config Release -j$(nproc)
```

> `GGML_NATIVE=ON` tối ưu cho CPU của máy đang build. Nếu cần chạy binary trên thiết bị khác, hãy cân nhắc khả năng tương thích CPU trước khi sử dụng tùy chọn này.

## 5. Tối ưu hiệu năng

### Tăng giới hạn file descriptor

```bash
ulimit -n 65536
```

### CPU affinity

RK3588 có 8 nhân CPU, gồm 4 nhân Cortex-A76 hiệu năng cao và 4 nhân Cortex-A55 tiết kiệm điện.

Có thể giới hạn chương trình chạy trên nhóm Cortex-A76:

```bash
taskset -c 4-7
```

Khi chạy `llama-cli`, có thể kết hợp trực tiếp:

```bash
taskset -c 4-7 ./build-npu/bin/llama-cli ...
```

### CPU, DDR và NPU frequency

Để đạt hiệu năng tốt hơn, nên sử dụng performance governor cho CPU và các thành phần hỗ trợ điều chỉnh tần số như DDR/NPU.

Việc thay đổi governor và tần số phụ thuộc vào kernel, device tree và cách phân phối driver của từng hệ điều hành. Kiểm tra các node tương ứng trước khi thay đổi.

## 6. Chạy mô hình LLM

Ví dụ chạy mô hình GGUF:

Tải về mô hình (yêu càu HF CLI đã cài)

```bash
hf download RootMonsteR/Qwen3-14B-Abliterated-GGUF qwen3-14b-abliterated-Q4_K_M.gguf --local-dir ./qwen3-14b
```

```bash
ulimit -n 65536

taskset -c 4-7 ./build-npu/bin/llama-cli \
    -m ./qwen3-14b/qwen3-14b-abliterated-Q4_K_M.gguf \
    -ngl 99 \
    -t 4
```

Trong đó:

| Tham số | Ý nghĩa |
|---|---|
| `-m` | Đường dẫn đến file mô hình GGUF |
| `-ngl 99` | Yêu cầu offload tối đa số layer có thể |
| `-t 4` | Sử dụng 4 CPU threads |
| `taskset -c 4-7` | Giới hạn tiến trình trên các CPU core 4–7 |

**Lưu ý:** `-ngl 99` không có nghĩa toàn bộ layer chắc chắn được chạy trên NPU. Số layer thực tế được offload phụ thuộc vào mô hình, định dạng quantization, bộ nhớ và khả năng hỗ trợ của backend.

## 7. Định dạng quantization

Theo hướng dẫn của dự án, các định dạng được hỗ trợ gồm:

- F16
- Q8_0
- Q4_0

Một số định dạng quantization khác, chẳng hạn Q4_K_M, có thể không được backend NPU hỗ trợ và có khả năng phải chạy bằng CPU.

Do đó, cần kiểm tra khả năng tương thích của mô hình trước khi sử dụng.

## 8. Troubleshooting

### Không tìm thấy NPU driver

Kiểm tra:

```bash
cat /sys/kernel/debug/rknpu/version
```

Nếu file không tồn tại, kiểm tra debugfs:

```bash
mount | grep debugfs
```

Nếu chưa mount:

```bash
sudo mount -t debugfs none /sys/kernel/debug
```

### Không tìm thấy thư viện runtime

Kiểm tra linker:

```bash
ldconfig -p | grep -E 'rknnrt|rkllmrt'
```

Nếu thư viện chưa xuất hiện, kiểm tra lại vị trí file `.so`, sau đó chạy:

```bash
sudo ldconfig
```

### Kiểm tra binary sau khi build

```bash
ls -lh build-npu/bin/llama-cli
```

## License

Please refer to the original project and the license files included in this repository.

---

**Project:** [thanhtantran/rk-llama.cpp](https://github.com/thanhtantran/rk-llama.cpp)

**Original project:** [invisiofficial/rk-llama.cpp](https://github.com/invisiofficial/rk-llama.cpp)

