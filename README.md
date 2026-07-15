# Oxford-IIIT Pet Classification using ResNet50 (Transfer Learning)

Pet Breed Classification using **Transfer Learning** with a pretrained **ResNet50** model on the **Oxford-IIIT Pet Dataset** using **PyTorch**.

---

## 📌 Overview

This project implements transfer learning using a pretrained **ResNet50** convolutional neural network to classify pet breeds from the **Oxford-IIIT Pet Dataset**. The project demonstrates image preprocessing, data augmentation, model training, and evaluation using PyTorch.

---

## 🚀 Features

- ✅ Transfer Learning with pretrained ResNet50
- ✅ PyTorch implementation
- ✅ Image preprocessing and normalization
- ✅ Data augmentation
- ✅ Fine-tuning the classification layer
- ✅ Model evaluation on the test dataset
- ✅ Accuracy visualization

---

## 📂 Dataset

This project uses the **Oxford-IIIT Pet Dataset**, which contains images of **37 cat and dog breeds**.

**Dataset Link:**
https://www.robots.ox.ac.uk/~vgg/data/pets/

---

## 🛠 Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pillow

---

## 🧠 Model

- **Architecture:** ResNet50
- **Framework:** PyTorch
- **Learning Method:** Transfer Learning
- **Optimizer:** Adam
- **Loss Function:** CrossEntropyLoss

---

## 📊 Results

| Metric | Value |
|--------|-------|
| **Training Accuracy** | **98.97%** |
| **Test Accuracy** | **91.22%** |

The pretrained ResNet50 model achieved excellent training performance while maintaining strong generalization on the unseen test dataset.

---

## 📁 Project Structure

```text
oxford-pets-classification-resnet50/
│
├── transfer_learning_resnet50.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/mahmouddashraff/oxford-pets-classification-resnet50.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

1. Clone the repository.
2. Install the required dependencies.
3. Open `transfer_learning_resnet50.ipynb`.
4. Run all notebook cells to:
   - Load the Oxford-IIIT Pet Dataset
   - Apply preprocessing and data augmentation
   - Train the ResNet50 model
   - Evaluate model performance
   - Visualize the results

---

## 📈 Future Improvements

- Train for additional epochs
- Experiment with EfficientNet and Vision Transformers (ViT)
- Hyperparameter tuning
- Learning rate scheduling
- Early stopping
- Grad-CAM visualization for model interpretability
- Deploy the model using Streamlit or Gradio

---

## 👨‍💻 Author

**Mahmoud Ashraf**

GitHub: https://github.com/mahmouddashraff

---

## 🙏 Acknowledgements

- Oxford Visual Geometry Group (VGG) for providing the Oxford-IIIT Pet Dataset.
- PyTorch and Torchvision teams for the deep learning framework and pretrained models.

---

## 📄 License

This project is provided for educational and research purposes.
