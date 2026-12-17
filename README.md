### Hi, I'm Nguyen Thanh Nam

High school Computer Science & AI researcher in **Da Nang, Vietnam**, focused on **model compression, physics-informed edge AI, and competitive programming (`C++`)**.

---

### Selected Research & Engineering

#### 1. ViSlim — Offline Vietnamese Multi-Dialect Speech Recognition
> *Code is currently **Private** pending Science & Engineering Fair (KHKT) evaluation; will be open-sourced under the MIT License afterward.*

- **Compression (vs. `PhoWhisper-small` 967 MB):** Compressed `12 enc / 12 dec` into `12 enc (FFN 2304) / 8 dec` (`151.5M` params, `1,971` Vietnamese tokens) via sensitivity-guided structured pruning, vocabulary pruning, and 4-bit QAT/ONNX → **`137.6 MB` (`7×` smaller than base `967 MB`)**.
- **Accuracy (ViMD Test · 2,026 utt · 10.87h):** **`9.89%` WER** *(95% CI: 9.50–10.32 · North 8.22% / Central 12.58% / South 9.40% · TER 0.42%)* — **`-4.13` pts WER vs. vanilla `PhoWhisper-small` (`14.02%`)**, with no statistically significant drop vs. the full `967 MB` fine-tuned pipeline (`9.65%`).
- **Offline Speed & App (`ViSlim Live`):** **`RTF 0.24`** (`4.2×` faster than real-time — processing 10s of audio in ~2.4s on **Apple M1 Pro CPU, 8 threads**, measured on ViMD Val `10.26h`; `RTF 0.47` on Xeon 10T), deployed in a 100% offline Flutter app (`Android / iOS / macOS`).

#### 2. HydroCast — Physics-Informed Deep Learning for River Surface Velocimetry
> *Applied ML/CV prototype combining optical flow (`DIS-Medium`) with a custom native-resolution Physics-Informed U-Net (`HydroNet v6`) to map 2D river velocity (`m/s`), eddy pockets, and current seams from monocular video.*

- **Model Size (vs. `NeuFlow v2` 40.2 MB ONNX):** `HydroNet v6` (`127K` params) quantized to **`216 KB` INT8 ONNX** (`534 KB` FP32) — **`~190×` smaller than `NeuFlow v2`**.
- **Accuracy (Held-Out Bodart Benchmark · 8,458 GT points):** `DIS-Med + HydroNet v6 INT8` achieves **`0.3048 m/s` EPE** *(95% CI: 0.3021–0.3077)* and **`14.35%` MAPE** — reducing MAPE by **`-7.94` pts vs. `DIS-Medium` baseline** (`22.29%`, `0.3357 m/s` EPE; paired Wilcoxon `p < 1e-18`) and outperforming `NeuFlow v2` (`27.33%` MAPE, `0.3868 m/s` EPE).
- **OOD Robustness & CPU Speed:** Cuts MAE by **`23.3%` vs. `DIS-Medium`** under 90°-rotated glare OOD tests (`0.1856 → 0.1424 m/s`), running at **`3.88 FPS` on CPU** (`4.4×` faster than `NeuFlow v2` at `0.88 FPS` on the same held-out benchmark), with Streamlit & Flutter offline interfaces.

---

### Core Stack
`Python` · `C++` · `Dart / Flutter` · `PyTorch` · `ONNX Runtime` · `OpenCV` · `Hugging Face` · `Git`
