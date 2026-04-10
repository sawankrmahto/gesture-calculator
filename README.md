# ✋ Gesture-Controlled Calculator

A smart web-based calculator that allows users to perform mathematical operations using **hand gestures** detected via webcam. This project uses real-time hand tracking and gesture recognition to replace traditional input methods like keyboard or mouse.

---

## 🚀 Features

* 🎥 Real-time webcam-based hand tracking
* ✋ Gesture recognition for numbers and operators
* ⏱️ Hold-to-confirm gesture system (prevents accidental inputs)
* 🧮 Full calculator functionality (+, −, ×, ÷, =)
* 📊 Calculation history (last 5 operations)
* 💻 Manual fallback (tap-pad) if camera is not available
* 🎨 Clean and responsive UI (supports dark mode)

---

## 🧠 How It Works

1. The webcam captures live video input
2. Hand landmarks are detected using MediaPipe
3. Finger positions are analyzed to identify gestures
4. Gestures are mapped to numbers and operations
5. Holding a gesture for a short duration confirms the input
6. The calculator processes the input and displays the result

---

## ✋ Gesture Controls

### 🔢 Numbers

| Gesture    | Output |
| ---------- | ------ |
| ☝️         | 1      |
| ✌️ (close) | 2      |
| 🤟🤟🤟     | 3      |
| 4 fingers  | 4      |
| ✋          | 5      |
| 👌         | 0      |

> Multi-digit numbers can be entered by showing digits sequentially.

---

### ➕ Operations

| Gesture       | Operation |
| ------------- | --------- |
| ✌️ (wide)     | +         |
| 🤘            | -         |
| 🤙            | ×         |
| 👍            | ÷         |
| ✊             | =         |
| ✋ (wide open) | Clear (C) |

---

## 🛠️ Tech Stack

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* MediaPipe (Hand Tracking)

---

## 📂 Project Structure

```
gesture-calculator/
│── index.html
│── README.md
```

---

## ⚙️ Setup & Run

1. Clone the repository

```bash
git clone https://github.com/your-username/gesture-calculator.git
```

2. Open the project in VS Code

3. Run using Live Server extension

4. Allow camera access when prompted

---

## 🌐 Demo

>https://github.com/sawankrmahto/gesture-calculator.git

---


## 🚧 Future Improvements

* Support for numbers 6–9 with advanced gestures
* Voice feedback system
* Mobile compatibility
* Custom gesture training using ML
* Multi-hand gesture support

---

## 💡 Inspiration

This project demonstrates how computer vision can be used to build **touchless interfaces**, making interactions more intuitive and futuristic.

---


---
