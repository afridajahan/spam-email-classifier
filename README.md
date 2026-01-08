# Spam Email Classifier using LSTM

This project is a **Spam vs Ham Email Classification** system built using **Deep Learning (LSTM)**.  
The model learns to classify emails as **spam** or **not spam (ham)** based on their text content.

This project was developed as part of my learning journey in **Machine Learning and Deep Learning**, using Python and TensorFlow.

---

## 🚀 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib & Seaborn
- NLTK
- TensorFlow / Keras
- Scikit-learn
- Jupyter Notebook

---

## 🧠 Model Architecture

- **Embedding Layer**
- **LSTM Layer**
- **Fully Connected Dense Layers**
- **Sigmoid Output Layer** for binary classification

Loss Function:
- Binary Crossentropy

Optimizer:
- Adam

Callbacks Used:
- EarlyStopping
- ReduceLROnPlateau

---

## 📊 Dataset

The dataset contains email text labeled as:
- `0` → Ham (Not Spam)
- `1` → Spam

Text preprocessing includes:
- Lowercasing
- Removing punctuation
- Stopword removal
- Tokenization & padding

---

## 🏋️ Training Results

- Training Accuracy: ~99%
- Validation Accuracy: ~96%
- Early stopping was used to prevent overfitting

---

## 👩‍💻 Author

**Afrida Jahan Marjia**  
CSE Student | Aspiring Machine Learning Engineer

## ⭐ Acknowledgements

- This project implementation is based on a tutorial from **GeeksforGeeks**.
- The code was followed and executed for learning and educational purposes.

## 📚 References

- GeeksforGeeks – Spam Email Classification using LSTM


