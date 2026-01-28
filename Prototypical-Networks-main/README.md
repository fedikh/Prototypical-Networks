# 🔥 Few-Shot Classification of Thermal Images Using Prototypical Networks

This project is part of a semester-long study focused on applying **Few-Shot Learning** techniques to industrial image classification tasks. Specifically, it uses **Prototypical Networks** to classify thermal images of induction motors under **normal and abnormal operating conditions** — a task where collecting large datasets is often difficult or costly.

---

## 🧠 Motivation

In many real-world industrial environments, especially in predictive maintenance, acquiring a large number of labeled thermal images for each fault type or operational state is not feasible. This project addresses that challenge using **Few-Shot Learning (FSL)**, where the model is trained to generalize from only a **few labeled examples per class**.

---

## ⚙️ Approach

We adopt the **Prototypical Networks** approach — a simple yet powerful meta-learning algorithm that:

- Computes a **prototype (mean embedding)** for each class.
- Classifies new instances based on their **distance to class prototypes**.

This approach is effective for **low-data regimes** and **quick adaptation** to new fault categories.

---

## 📂 Dataset

**Name**: Thermal Images of Induction Motors  
**Classes**: 
- Normal Operation  
- Abnormal Operation  

**Type**: Grayscale thermal images captured from motors in real operating conditions.  
**Use Case**: Predictive maintenance, anomaly detection

---

## 📊 Summary

| Component         | Description                            |
|------------------|----------------------------------------|
| Task              | Image classification (Few-Shot)       |
| Model             | Prototypical Networks                  |
| Domain            | Industrial thermal image analysis      |
| Main Challenge    | Lack of large labeled datasets         |
| Application       | Predictive maintenance, fault detection |

---

## 🛠️ Requirements

- Python 3.x
- PyTorch
- NumPy
- Matplotlib
- Scikit-learn

---

## 📌 How to Run

1. Clone the repository
2. Install dependencies using `pip install -r requirements.txt`
3. Run the Jupyter Notebook:  
