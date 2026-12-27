<div align="center">

# Hasan Bahçeci

### `Computer Engineering · Robotics & Embedded AI`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hasanbahceci)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:hasan.bahceci021@gmail.com)
[![Demo](https://img.shields.io/badge/Live_Demo-FF4B4B?style=flat-square&logo=huggingface&logoColor=white)](https://hasanbahceci-voice-assistant.hf.space)

<br/>

*Autonomous systems from perception to actuation —*  
*ROS2, sensor fusion, edge inference, and embedded firmware.*

</div>

---

## ⚡ Projects

<table>
<tr>
<td width="50%" valign="top">

### 🧱 Surface Anomaly Detector
**YOLOv8 · ONNX · TensorRT · Edge Inference**

Concrete crack detection for infrastructure inspection. A 1.4M-parameter YOLOv8-nano classifier trained on SDNET2018 (56K patches) runs as a sliding window over full photos and outputs a crack heatmap with flagged regions. Evaluated on a per-photo split with bootstrap confidence intervals; installable CLI, CI-tested.

`Cracked F1 0.835 (95% CI 0.80–0.87) · 0.77 ms/patch TensorRT FP16`

[![GitHub](https://img.shields.io/badge/GitHub-surface--anomaly--detector-black?style=flat-square&logo=github)](https://github.com/hasanbahcecii/surface-anomaly-detector)

</td>
<td width="50%" valign="top">

### 🔧 ArduCore
**AVR · Register-level C/C++ · FSM · Binary UART Protocol**

Sub-system controller on ATmega328P with no Arduino Servo or `analogRead()`. Register-level USART, Timer1 PWM and interrupt-driven ADC drivers; PCINT echo capture; 5-state FSM with latched fault recovery and watchdog. Native unit tests and simavr end-to-end tests run in CI.

`v0.8 · STM32 port on the roadmap`

[![GitHub](https://img.shields.io/badge/GitHub-ArduCore-black?style=flat-square&logo=github)](https://github.com/hasanbahcecii/ArduCore)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌫️ Air Quality Forecasting
**PyTorch · FastAPI · Streamlit · Time-Series**

Hourly NO₂ forecasting from a 72-hour, 7-feature sensor window (UCI Air Quality, 9.3K samples). End-to-end pipeline: interpolation → normalization → 2-layer LSTM → FastAPI service on Render → Streamlit UI.

`MAE 46.65 μg/m³ · RMSE 59.73 μg/m³`

[![Demo](https://img.shields.io/badge/Demo-Streamlit-FF4B4B?style=flat-square)](https://air-quality-prediction-ehb9tnezgfquw42hvveumr.streamlit.app)
[![API](https://img.shields.io/badge/API-Swagger-009688?style=flat-square&logo=fastapi&logoColor=white)](https://air-quality-api-wuxw.onrender.com/docs)
[![GitHub](https://img.shields.io/badge/GitHub-air--quality--prediction-black?style=flat-square&logo=github)](https://github.com/hasanbahcecii/air-quality-prediction)

</td>
<td width="50%" valign="top">

### 🎙️ LLM Voice Assistant
**STT → LLM → TTS · Gradio · Local Gemma 3 4B**

English/Turkish voice assistant with a browser UI and a CLI that share one response service. Streams replies from a quantized Gemma 3 4B (GGUF) running on 2 CPU cores, with no paid API. Wake-word mode in the CLI, Edge TTS voice output, per-session history.

[![Demo](https://img.shields.io/badge/Demo-HuggingFace-yellow?style=flat-square)](https://hasanbahceci-voice-assistant.hf.space)
[![GitHub](https://img.shields.io/badge/GitHub-voice__assistant-black?style=flat-square&logo=github)](https://github.com/hasanbahcecii/voice_assistant)

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

**Robotics & Embedded**

![ROS2](https://img.shields.io/badge/ROS2_Humble-22314E?style=flat-square&logo=ros&logoColor=white)
![C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

`NVIDIA Jetson TX2 · CAN bus · GigE Vision · STM32 · AVR/ATmega328P · Arduino · Verilog · TensorRT · Docker`

**AI / ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

`CNN · LSTM · GRU · TCN · GNN · Transformer · YOLOv8 · UKF · Transfer Learning · Time-Series · Computer Vision`

**Deployment & Tools**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

`REST APIs · ONNX Runtime · TensorRT · Hugging Face Spaces · pytest · Google Colab`

**Mobile**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

`Dart`

---

## 🎓 Education

| | |
|---|---|
| **Erzurum Technical University** | B.Sc. Computer Engineering (English) · 2022–2027 |
| **Politechnika Lubelska** | Erasmus+ Exchange · Oct 2024 – Feb 2025 |

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:0d1117&height=80&section=footer" width="100%"/>
</div>
