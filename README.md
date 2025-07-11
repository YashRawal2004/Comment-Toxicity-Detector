# 💬 Toxic Comment Classifier

This is a web-based application that detects toxic behavior in text comments using a deep learning model. It flags various types of toxicity such as **insults**, **threats**, or **identity hate**, and informs users if no significant toxicity is found.

## 🧠 Model Overview
The model is built using TensorFlow's Keras API with the following architecture:
- Embedding Layer
- Bidirectional LSTM
- Dense Layers (128 → 256 → 128 units)
- Output Layer with 6 sigmoid units for multi-label classification

## 🖥 Interface
The front-end is built using **Gradio**. The user can:
- Enter a comment
- View detected toxicity categories
- Flag the comment if it contains toxic content
- Try out predefined examples for both toxic and non-toxic texts

## 🚀 How to Run Locally

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/toxic-comment-classifier.git
cd toxic-comment-classifier
```

### 2. Install Dependencies
Ensure Python 3.8+ is installed, then run:
```bash
pip install -r requirements.txt
```

### 3. Launch the App
Open the `app.ipynb` Jupyter Notebook and run all cells, or use:
```bash
jupyter notebook app.ipynb
```
This will launch the toxic comment classifier in your browser.

## 📦 Dependencies
See `requirements.txt` for the full list of Python libraries.


## 🛠 Built With
- [TensorFlow](https://www.tensorflow.org/)
- [Gradio](https://gradio.app/)
- [Jupyter Notebook](https://jupyter.org/)
