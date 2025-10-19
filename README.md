

# ⚽ Football Match Result Prediction (Season 2023/24)

This project is an **AI-powered football match outcome predictor** built using **Python, Pandas, Scikit-learn, and TensorFlow (Keras)**.  
It analyzes **match statistics** (shots, fouls, corners, cards, goals, etc.) from the **2023/24 season** and trains a neural network to predict whether a match will end in a **Home Win**, **Draw**, or **Away Win**.

---

## 🧠 Project Overview

The model learns from post-match statistics to understand how key factors — such as shots on target, fouls, and goals — correlate with match outcomes.  
This serves as an excellent starting point for football analytics or sports data science projects.

**Goal:** Build a classification model that predicts the final result (H/D/A) using historical match data.

---

## 📊 Dataset

- File: `season-2324.csv`  
- Contains standard match statistics such as:
  - `FTHG` – Full-time Home Goals  
  - `FTAG` – Full-time Away Goals  
  - `HST` / `AST` – Shots on Target  
  - `HS` / `AS` – Total Shots  
  - `HF` / `AF` – Fouls  
  - `HC` / `AC` – Corners  
  - `HY` / `AY` – Yellow Cards  
  - `HR` / `AR` – Red Cards  
  - `HTHG` / `HTAG` – Half-Time Goals  

---

## ⚙️ Model Architecture

Implemented using **TensorFlow Keras Sequential API**:

```python
model = Sequential()
model.add(Dense(16, input_dim=16, activation='relu'))
model.add(Dense(16, activation='relu'))
model.add(Dense(3, activation='softmax'))
````

* Optimizer: `Adam`
* Loss: `categorical_crossentropy`
* Metrics: `accuracy`
* Training epochs: 50
* Batch size: 8

---

## 📈 Results

After training and testing on an 80/20 split:

* **Metric:** Accuracy
* **Output Example:**

  ```
  Test Accuracy: 68.45%
  ```

---

## 🧩 Example Prediction

```python
sample = np.array([[2, 1, 5, 4, 10, 8, 14, 12, 5, 4, 2, 3, 0, 1, 1, 1]])
sample = scaler.transform(sample)
prediction = model.predict(sample)

labels = ['Home Win', 'Draw', 'Away Win']
print("Prediction:", labels[np.argmax(prediction)])
```

Example output:

```
Prediction: Home Win
```

---

## 🚀 Future Improvements

Next steps to make this project *real-world ready*:

* ✅ Add **Elo ratings** or team strength scores
* ✅ Include **form trends** (last 5 matches)
* ✅ Use **only pre-match features** to avoid data leakage
* ✅ Build a **Flask or React interface** for live predictions
* ✅ Experiment with **XGBoost** and **Random Forests**

---

## 🧰 Tech Stack

* **Python 3.10+**
* **Pandas** — data manipulation
* **NumPy** — numerical computations
* **Scikit-learn** — preprocessing & evaluation
* **TensorFlow / Keras** — deep learning
* **Matplotlib / Seaborn (optional)** — visualizations

---

## 📦 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/football-prediction-ai.git
   ```
2. Open the notebook in Google Colab or Jupyter.
3. Upload the dataset (`season-2324.csv`).
4. Run all cells.
5. Observe the model’s accuracy and predictions.

---

## 👨‍💻 Author

**Omar Mog**
AI & Web Developer | Passionate about football analytics and data-driven insights
📫 Reach me on [GitHub](https://github.com/yourusername)

---

## ⭐ License

This project is licensed under the **MIT License** — feel free to use and modify it.

---

### 🏆 Acknowledgments

Thanks to:

* [TensorFlow](https://www.tensorflow.org/)
* [Scikit-learn](https://scikit-learn.org/)
* [Football-data.co.uk](https://www.football-data.co.uk/) for open football statistics

---

*“Turning football passion into data intelligence.”*



Would you like me to add a **“Project Demo” section** (e.g. how it looks when predicting or a Colab badge so people can run it instantly)? It makes your GitHub page look extra professional.
```
