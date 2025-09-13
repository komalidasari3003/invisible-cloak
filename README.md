# 🧙 Invisibility Cloak (OpenCV + Python)

A fun computer vision project that creates a real-life **invisibility cloak** effect using your webcam.  
It works by detecting a specific color (red, blue, or green) and replacing it with the background.

---

## 📂 Project Structure

```
invisibility-cloak-main/
│
├── invisibility_cloak.py   # OpenCV-based cloak effect (real-time)
├── streamlit_app.py        # Streamlit web app version
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation
```

---

## ⚙️ Requirements

- Python 3.7+  
- A working webcam  
- Packages listed in `requirements.txt`

To install dependencies:

```bash
pip install -r requirements.txt
```

For the Streamlit app:

```bash
pip install streamlit pillow
```

---

## ▶️ Running the Cloak (OpenCV version)

Start the program:

```bash
python invisibility_cloak.py
```

Controls inside the OpenCV window:

- **b** → Capture background (make sure you move out of the frame first)  
- **1** → Use **red** cloak  
- **2** → Use **blue** cloak  
- **3** → Use **green** cloak  
- **h** → Show/Hide HSV sliders for fine-tuning color detection  
- **q** → Quit the program  

---

## 🌐 Running the Streamlit Web App

Run the app with:

```bash
streamlit run streamlit_app.py
```

Then open the local URL (e.g., `http://localhost:8501`) in your browser.  
You can capture the background and apply the cloak effect via the UI.

---

## 🎯 Tips for Best Results

- Use a **bright solid color cloak** (preferably red, blue, or green).  
- Ensure that the cloak color does not appear in your background.  
- Capture the background when the scene is **static and clear** (no person visible).  
- Good lighting improves color detection.  
- Use HSV sliders (`h` key) if detection is imperfect.

---

## 📸 Demo

1. Start the program.  
2. Clear the frame → Press `b` to capture background.  
3. Come back into the frame holding/wearing your colored cloth.  
4. Watch the cloak area turn invisible! 🪄  

---

## 📖 Credits

- Built with [OpenCV](https://opencv.org/) and [NumPy](https://numpy.org/).  
- Inspired by the Harry Potter **Invisibility Cloak** idea.  
