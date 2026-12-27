<img src="assets/banner.svg" alt="Hasan Bahçeci — Robotics, embedded systems and edge AI." width="100%"/>

I'm a computer engineering student working on robotics and embedded AI: perception models, getting them to run on small hardware, and the firmware underneath. I care about numbers I can defend, so my projects come with baselines, honest error analysis and the limits written down.

Right now I'm working on crack detection for infrastructure inspection, register-level AVR firmware, and target selection for a TEKNOFEST combat UAV.

## 🛠️ Projects

- **[surface-anomaly-detector](https://github.com/hasanbahcecii/surface-anomaly-detector)**: finds cracks in concrete photos with a 1.4M-parameter YOLOv8 classifier, exported to ONNX and TensorRT (0.77 ms per patch on a T4, cracked-class F1 0.835).
- **[ArduCore](https://github.com/hasanbahcecii/ArduCore)**: ATmega328P controller written against the registers (USART, Timer1 PWM, ADC, watchdog), with a binary UART protocol and tests that run the real firmware in a simulator.
- **[uav-target-selection](https://github.com/hasanbahcecii/uav-target-selection)**: benchmark of TCN, GNN and Transformer models for picking a lock-on target among rival UAVs; the Transformer reached 91.5% and runs under 1 ms. Code is private for the competition, results are public.
- **[voice_assistant](https://github.com/hasanbahcecii/voice_assistant)**: English/Turkish voice assistant running Gemma 3 4B on two CPU cores, no paid API. [Try it](https://hasanbahceci-voice-assistant.hf.space).
- **[air-quality-prediction](https://github.com/hasanbahcecii/air-quality-prediction)**: hourly NO₂ forecasting with an LSTM, served through FastAPI with a Streamlit front end. [Demo](https://air-quality-prediction-ehb9tnezgfquw42hvveumr.streamlit.app).
- **[sensor-fault-detection](https://github.com/hasanbahcecii/sensor-fault-detection)**: LSTM-FCN on 590 manufacturing sensors, with a write-up of why the faulty class barely separates.

## 🧰 Stack

**Embedded & robotics:** C/C++ · AVR/ATmega328P · STM32 · ROS2 Humble · CAN bus · NVIDIA Jetson · Verilog · Linux<br/>
**ML:** PyTorch · TensorFlow · scikit-learn · YOLOv8 · CNN, LSTM, GRU, TCN, GNN, Transformer · UKF<br/>
**Deployment:** ONNX Runtime · TensorRT · FastAPI · Streamlit · Gradio · Docker · Hugging Face Spaces<br/>
**Tools:** Git · GitHub Actions · pytest · Google Colab · Flutter/Dart

## 🎓 Education

**Erzurum Technical University**: B.Sc. Computer Engineering (English), 2022–2027<br/>
**Politechnika Lubelska**: Erasmus+ exchange, Oct 2024 – Feb 2025

## 📫 Find me

[LinkedIn](https://www.linkedin.com/in/hasanbahceci) · [Email](mailto:hasan.bahceci021@gmail.com)
