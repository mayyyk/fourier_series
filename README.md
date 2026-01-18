# Fourier Series Visualizer

**Interactive platform for decomposing square waves into sine wave harmonics using real-time Fourier series approximation.**

---

## 📸 Demo

[streamlit-app-2026-01-18-13-15-04.webm](https://github.com/user-attachments/assets/f9306a6b-e462-4fee-a1b5-7d408a131e03)

---

## About

This application demonstrates the mathematical foundation of Fourier analysis by visualizing how complex waveforms (square waves) can be synthesized from a sum of simple sine waves.  It implements the Fourier series decomposition theorem, showing that any periodic signal can be represented as an infinite sum of harmonics with specific amplitudes and frequencies.

**Problem it solves:** Understanding Fourier transforms is critical in signal processing, communications, and control systems, but the concept remains abstract without visualization.  This tool provides immediate feedback on how harmonic count affects approximation accuracy, illustrates the Gibbs phenomenon (overshoot at discontinuities), and displays the frequency-domain representation—bridging time-domain and frequency-domain analysis. 

---

## 🛠️ Tech Stack

- **Python 3.x** - Core runtime
- **Streamlit** - Interactive web framework
- **NumPy** - Numerical computation and array operations
- **Matplotlib** - Time-domain and frequency-domain plotting
- **SciPy** - Scientific computing utilities

---

## ✨ Key Features

- **Parametric Harmonic Synthesis** – Adjust the number of harmonics (1-100) and observe real-time convergence to the target square wave
- **Quantitative Error Metrics** – Mean Squared Error (MSE) calculation displaying approximation quality percentage
- **Frequency Spectrum Visualization** – Stem plot showing Fourier coefficients (amplitudes) for odd harmonics with corresponding frequencies
- **Gibbs Phenomenon Detection** – Visual demonstration of overshoot artifacts near signal discontinuities, a fundamental DSP concept

---

## 🚀 Installation & Usage

**Install dependencies:**
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**Run the application:**
```bash
streamlit run app.py
```

The browser will launch automatically at `http://localhost:8501`. Use the sidebar sliders to modify signal frequency (1-10 Hz) and harmonic count, then observe the waveform reconstruction and frequency spectrum in real-time.

---

## 📖 Use Cases

- Educational demonstrations for signals and systems coursework
- Visualizing the relationship between time-domain and frequency-domain representations
- Prototyping filter design and spectral analysis pipelines
- Understanding bandwidth limitations in communication systems

---

## 🔬 Mathematical Background

The square wave approximation uses the Fourier series formula:

```
f(t) = Σ (4/πn) · sin(n·ω·t)  [n = 1, 3, 5, 7, ...]
```

Where only odd harmonics contribute (even harmonics have zero amplitude due to waveform symmetry).

---

**License**:  MIT  
**Author**: [@mayyyk](https://github.com/mayyyk)
