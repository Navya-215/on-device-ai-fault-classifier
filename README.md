# On-Device AI Fault Classifier

> **TinyML vibration fault detection running entirely on ESP32-S3 — no cloud, no latency.**
>
> ## Overview
>
> A 3-class vibration fault classifier trained with Edge Impulse and deployed on an ESP32-S3 microcontroller using CMSIS-NN kernels. The model detects machine faults in real time directly on the edge device, with no cloud dependency.
>
> | Metric | Value |
> |--------|-------|
> | Classes | Normal / Imbalance / Bearing Wear |
> | Inference Time | 18 ms |
> | Test Accuracy | 91.4% |
> | Model Size (INT8) | ~218 KB |
> | Target MCU | ESP32-S3 |
>
> ## Features
>
> - **Edge Impulse** training pipeline on real accelerometer data
> - - **INT8 quantization** from FP32 — 5x size reduction with no measurable accuracy loss
>   - - **CMSIS-NN** optimized kernels for fast on-device inference
>     - - **Zero cloud dependency** — all inference runs locally on MCU
>       - - Full dataset, training pipeline, and firmware included
>        
>         - ## Hardware
>        
>         - - ESP32-S3 development board
>           - - MEMS accelerometer (I2C/SPI)
>             - - USB serial for data logging
>              
>               - ## Project Structure
>              
>               - ```
>                 on-device-ai-fault-classifier/
>                 ├── dataset/              # Raw accelerometer data (normal/imbalance/bearing_wear)
>                 ├── edge_impulse/         # Edge Impulse project export
>                 ├── firmware/             # ESP32-S3 firmware (ESP-IDF / Arduino)
>                 │   ├── main/
>                 │   │   ├── main.c
>                 │   │   └── model/        # Quantized INT8 model (TFLite Micro)
>                 ├── notebooks/            # Training & evaluation notebooks
>                 └── README.md
>                 ```
>
> ## Getting Started
>
> ### 1. Clone the repo
> ```bash
> git clone https://github.com/Navya-215/on-device-ai-fault-classifier.git
> ```
>
> ### 2. Flash the firmware
> ```bash
> cd firmware
> idf.py build flash monitor
> ```
>
> ### 3. View inference output
> The board streams classification results over UART at 115200 baud:
> ```
> [FAULT CLASSIFIER] Class: NORMAL       | Confidence: 97.2%
> [FAULT CLASSIFIER] Class: BEARING_WEAR | Confidence: 88.5%
> ```
>
> ## Model Pipeline
>
> 1. **Data Collection** — Accelerometer data collected at 200 Hz across 3 fault states
> 2. 2. **Feature Extraction** — Spectral analysis + time-domain features via Edge Impulse DSP
>    3. 3. **Training** — MobileNet-derived CNN trained on Edge Impulse Studio
>       4. 4. **Quantization** — FP32 → INT8 post-training quantization
>          5. 5. **Deployment** — TFLite Micro + CMSIS-NN on ESP32-S3
>            
>             6. ## Tech Stack
>            
>             7. `C` `ESP-IDF` `TensorFlow Lite Micro` `Edge Impulse` `CMSIS-NN` `INT8 Quantization` `ESP32-S3`
>            
>             8. ## Author
>
> **Navya S** — Embedded Software Engineer
> [LinkedIn](https://www.linkedin.com/in/navya-s-7219b13a6) | [GitHub](https://github.com/Navya-215)
