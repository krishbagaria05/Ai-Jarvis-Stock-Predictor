# 🤖 J.A.R.V.I.S — AI Desktop Assistant
### Voice-Controlled | Real-Time Stock Prediction | Time-Series Regression | Python

---

## 📁 Project Structure

```text
jarvis_project/
├── jarvis.py           ← Main application (run this)
├── requirements.txt    ← All Python dependencies
└── README.md           ← This file
```

---

## 🛠 STEP-BY-STEP SETUP (Beginner Friendly)

### STEP 1 — Install Python
- Download Python 3.10 or newer from: https://python.org/downloads
- During install, ✅ CHECK "Add Python to PATH"
- Verify installation:
```bash
python --version
```

---

### STEP 2 — Install VS Code
- Download from: https://code.visualstudio.com
- Install the **Python extension** (search "Python" in Extensions sidebar)

---

### STEP 3 — Open the Project in VS Code
1. Open VS Code
2. Click **File → Open Folder**
3. Select the `jarvis_project` folder

---

### STEP 4 — Open the Terminal in VS Code
- Press **Ctrl + `** (backtick key)
- Terminal will open at the bottom

---

### STEP 5 — Install Dependencies

**Windows:**
```bash
pip install -r requirements.txt
```

**Mac / Linux:**
```bash
pip3 install -r requirements.txt
```

### If `pyaudio` fails:

**Windows**
```bash
pip install pipwin
pipwin install pyaudio
```

**Mac**
```bash
brew install portaudio
pip install pyaudio
```

---

### STEP 6 — Run JARVIS

```bash
python jarvis.py
```

The JARVIS desktop assistant will launch 🎉

---

## 🎮 How to Use JARVIS

| Command | What it does |
|---|---|
| `hello` | JARVIS greets you |
| `what time is it` | Tells current time |
| `what is today's date` | Tells current date |
| `predict AAPL stock` | Predicts stock trend using real data |
| `open YouTube` | Opens YouTube |
| `open Google` | Opens Google |
| `system info` | Shows CPU & RAM usage |
| `tell me a joke` | JARVIS tells a joke |
| `search machine learning` | Opens Wikipedia |
| `help` | Lists available commands |

---

## 🎤 Voice Input
- Click the **🎤 microphone button**
- Speak clearly
- JARVIS processes the command and responds using voice + terminal output

---

## 📈 Real-Time Stock Prediction
- Enter a stock ticker (Example: `AAPL`, `TSLA`, `MSFT`)
- Click **CHART**
- JARVIS fetches **real-world stock market data** using `yfinance`
- Uses **Linear Regression** to analyse trends
- Displays a prediction chart for future movement

---

## 🔧 Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` |
| Voice not working | Check microphone permissions |
| `pyaudio` install fails | Use the special install instructions above |
| Chart not showing | Install matplotlib |
| `python` not found | Use `python3` |

---

## 📦 Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.x | Core language |
| Pandas | Time-series data handling |
| NumPy | Numerical computation |
| Seaborn + Matplotlib | Data visualisation |
| scikit-learn | Linear Regression model |
| yfinance | Real-world stock market data |
| SpeechRecognition | Voice input |
| pyttsx3 | Text-to-speech |
| Tkinter | Desktop GUI |

---

## 🚀 Features
✅ Voice-Controlled AI Assistant  
✅ Desktop GUI using Tkinter  
✅ Real-Time Stock Market Data using yfinance  
✅ Stock Trend Prediction using Linear Regression  
✅ Voice Response + Command Processing  
✅ Web Search and Utility Commands  

---

*Project: SIC/AI/002 — Voice-Controlled Assistant (Jarvis Style)*  
*Predicts stock prices using real-world market data fetched through yfinance.*  
*Methods: Time-Series Analysis + Linear Regression + Live Stock Data*
