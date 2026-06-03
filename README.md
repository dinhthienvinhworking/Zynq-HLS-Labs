# Zynq HLS Labs - Matrix Multiplication Optimization

## Mô tả
Bài thực hành thiết kế phần cứng sử dụng **Vitis HLS 2022.2** để tổng hợp và tối ưu hóa bộ nhân ma trận 5×5 từ code C++ sang mạch số RTL trên FPGA Zynq-7000.

Dự án bao gồm 3 bài tập:
- **Exercise 3A** — Tạo project HLS, chạy C Simulation kiểm tra tính đúng đắn
- **Exercise 3B** — Tối ưu hóa thiết kế qua 5 solutions (Pipeline, Array Reshape)
- **Exercise 3C** — Phân tích Interface Synthesis (AXI4, ap_memory, ap_ctrl_hs)

---

## Chức năng

Tổng hợp phần cứng thực hiện phép nhân 2 ma trận vuông 5×5:

$$C = A \times B$$

Trong đó:
- `inA[5][5]` — Ma trận đầu vào A, kiểu `ap_int<8>` (8-bit signed)
- `inB[5][5]` — Ma trận đầu vào B, kiểu `ap_int<8>` (8-bit signed)
- `prod[5][5]` — Ma trận kết quả C, kiểu `ap_int<16>` (16-bit signed)

---

## Exercise 3B — Kết Quả Tối Ưu Hóa (5 Solutions)

### A. Timing

| Solution | Target (ns) | Estimated (ns) | Timing |
|---|---|---|---|
| Solution 1 | 10 | 6.967 | ✅ Đạt |
| Solution 2 | 10 | 6.706 | ✅ Đạt |
| Solution 3 | 5  | 3.430 | ✅ Đạt |
| Solution 4 | 5  | 3.570 | ✅ Đạt |
| Solution 5 | 5  | 3.372 | ✅ Đạt |

### B. Latency & Interval

| Solution | Latency (cycles) | Interval (cycles) | Thời gian (ns) | Cải thiện |
|---|---|---|---|---|
| Solution 1 (Baseline)            | 81  | 82  | 810 ns  | Baseline |
| Solution 2 (PIPELINE Product)    | 131 | 132 | 1310 ns | ❌ Chậm hơn 1.6× |
| Solution 3 (PIPELINE Col)        | 86  | 87  | 430 ns  | ✅ Nhanh hơn 1.9× |
| Solution 4 (PIPELINE + RESHAPE)  | 63  | 64  | 315 ns  | ✅ Nhanh hơn 2.6× |
| Solution 5 (PIPELINE Function)   | 27  | 13  | 135 ns  | ✅ Nhanh hơn **6×** |

### C. Chi Tiết Loop

| Solution | Directive | Loop chính | Iter. Latency | II đạt | II target | Trip Count | Pipeline |
|---|---|---|---|---|---|---|---|
| 1 | Không | Row_Col        | 8  | 3 | 1 | 25  | Yes |
| 2 | PIPELINE Product | Row_Col_Product | 6  | **1** ✅ | 1 | **125** | Yes |
| 3 | PIPELINE Col | Row_Col        | 13 | 3 | 1 | 25  | Yes |
| 4 | PIPELINE Col + ARRAY_RESHAPE | Row_Col | 14 | 2 | 1 | 25  | Yes |
| 5 | PIPELINE Function | N/A (unrolled) | — | — | — | —   | Yes |

### Nhận Xét

- **Solution 1**: Vitis HLS 2022.2 tự động pipeline vòng `Row_Col` ngay từ baseline → Latency 81 cycles (810 ns).
- **Solution 2**: PIPELINE trên `Product` khiến HLS flatten 3 vòng thành `Row_Col_Product` (Trip Count=125). Đạt II=1 nhưng tổng latency tăng (1310 ns) do số iterations lớn hơn.
- **Solution 3**: PIPELINE trên `Col` với clock 5 ns. Product unroll ×5 → cần 5 lần đọc BRAM đồng thời → Resource Limitation → II=3.
- **Solution 4**: ARRAY_RESHAPE cho `inA` (dim=2), `inB` (dim=1), `prod` (dim=2) giải quyết Resource Limitation → II giảm từ 3 xuống 2. Còn Memory Dependency trên `prod` (toán tử `+=`).
- **Solution 5**: PIPELINE cấp hàm → unroll toàn bộ (125 DSP song song) → Latency thấp nhất 27 cycles (135 ns), cải thiện 6× so với baseline. Interval=13.

---

## Công cụ

- **Vitis HLS 2022.2** — High-Level Synthesis
- **Target Device:** `xc7z020-clg484-1` (Zynq-7020, PYNQ-Z2 / ZedBoard)
- **Ngôn ngữ:** C++ (HLS), Tcl

---

## Cấu Trúc Thư Mục

```
HLS_Labs/
├── tut3A/
│   ├── matrix_mult.h           # Header: định nghĩa kiểu dữ liệu, N=5
│   ├── matrix_mult.cpp         # Hàm nhân ma trận (top function)
│   ├── matrix_mult_test.cpp    # Testbench C++ (kiểm tra kết quả)
│   └── run_hls.tcl             # Tcl script: tạo project + C Simulation
│
├── tut3B/
│   ├── matrix_mult.h           # Giống tut3A
│   ├── matrix_mult.cpp         # Giống tut3A
│   └── matrix_mult_test.cpp    # Giống tut3A
│   (Directives thêm qua GUI — 5 solutions)
│
├── tut3C/
│   ├── matrix_mult.h           # Giống tut3A
│   ├── matrix_mult.cpp         # Giống tut3A
│   ├── matrix_mult_test.cpp    # Giống tut3A
│   └── run_hls.tcl             # Tcl script: Interface Synthesis
│
└── .gitignore                  # Loại trừ file synthesis tự động
```

---

## Cách Chạy

### Exercise 3A — Dùng Tcl Script
```bash
cd tut3A
vitis_hls -f run_hls.tcl
```

### Exercise 3B — Dùng Vitis HLS GUI
```
File > Open Project > tut3B/matrix_mult_prj
→ Thêm directives qua tab Directives
→ Run C Synthesis
```

### Exercise 3C — Dùng Tcl Script
```bash
cd tut3C
vitis_hls -f run_hls.tcl
```
