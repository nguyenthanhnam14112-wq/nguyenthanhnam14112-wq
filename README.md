### Hi, I'm Nguyen Thanh Nam

High school CS & AI researcher in **Da Nang, Vietnam** — focusing on **model compression, privacy-first edge AI, and C++ algorithms**.

---

### Selected Research

#### 1. ViSlim — Privacy-First Offline Vietnamese Multi-Dialect ASR
> *Repository is **Private** pending KHKT evaluation; will be open-sourced under MIT afterward.*

- **Compression:** Compressed `PhoWhisper-small` (`967 MB`) → **`137.6 MB` (`7×` smaller)** 4-bit ONNX (`12 enc FFN-2304 / 8 dec`, `151.5M` params, `1,971` Vietnamese tokens) via sensitivity-guided structured pruning, vocab pruning, and 4-bit QAT.
- **Accuracy (ViMD Test · 2,026 utt · 10.87h):** **`9.89%` WER** *(North 8.22% · Central 12.58% · South 9.40% · TER 0.42%)* — **`-4.13` pts vs. vanilla `PhoWhisper-small` (`14.02%`)**, statistically on par with the full `967 MB` fine-tuned model (`9.65%`).
- **Speed (`ViSlim Live`):** **`RTF 0.24`** (`4.2×` real-time on Apple M1 Pro CPU, 8T; `RTF 0.47` on Xeon 10T), running 100% offline on `Android / iOS / macOS`.
- **Applications & Privacy:** Built for **live captions, voice-to-text notes, and cross-dialect conversation** (with built-in dialect-to-standard Vietnamese normalization) in offline/low-connectivity settings. All audio stays strictly on-device — **preventing unauthorized data collection/leaks**, enhancing **data safety**, and enabling **personalized local speech processing** without cloud servers.

#### 2. HydroCast — Physics-Informed Edge AI for River Surface Velocimetry
- **Model:** Custom Physics-Informed U-Net (`HydroNet v6`, `127K` params) quantized to **`216 KB` INT8 ONNX** — **`~190×` smaller than `NeuFlow v2` (`40.2 MB`)**, paired with `DIS-Medium` optical flow to map 2D velocity (`m/s`), eddies, and current seams from monocular video.
- **Accuracy (Bodart Held-Out · 8,458 GT pts):** **`0.3048 m/s` EPE · `14.35%` MAPE** — **`-7.94` pts MAPE vs. `DIS-Medium`** (`22.29%`, Wilcoxon `p < 1e-18`) and better than `NeuFlow v2` (`27.33%`).
- **Robustness & Speed:** **`-23.3%` MAE vs. `DIS-Medium`** under 90°-rotated glare OOD tests; **`3.88 FPS` on CPU** (`4.4×` faster than `NeuFlow v2` at `0.88 FPS`), with Streamlit & Flutter offline apps.

---

### Core Stack
`Python` · `C++` · `Dart / Flutter` · `PyTorch` · `ONNX Runtime` · `OpenCV` · `Hugging Face` · `Git`
