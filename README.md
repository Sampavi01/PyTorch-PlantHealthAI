
# 🌿 Plant Disease Classifier

<p align="center">
  <img src="https://img.icons8.com/color/96/000000/plant-under-sun.png" alt="Plant Disease"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch Badge"/>
  <img src="https://img.shields.io/badge/Model-CNN-3776AB?logo=python&logoColor=white" alt="CNN Badge"/>
</p>

A deep learning project for classifying plant diseases from leaf images using PyTorch. This project leverages the PlantVillage dataset and provides tools for training, evaluation, and visualization (including Grad-CAM heatmaps).

---

## 🚀 Features
- **Custom CNN (LeafNet)** for robust plant disease classification
- 📊 **Training, validation, and test splits**
- 🏆 **Model checkpointing and early stopping**
- 🔥 **Grad-CAM visualization** for model interpretability
- 📈 **Learning curve plots**
- 🖼️ **Sample image visualization**
- 📝 **Easy configuration and deployment**

---

## 🗂️ Project Structure
```
├── PlantVillage/                # Dataset (not tracked in git)
├── best_model.pth               # Trained model weights
├── plant_disease_model.onnx     # Exported ONNX model
├── model_config.json            # Model configuration
├── label_encoder.pkl            # Label encoder
├── inference_transform.pkl      # Inference transforms
├── class_names.json             # Class names
├── learning_curves.png          # Training curves
├── requirements.txt             # Python dependencies
├── .gitignore                   # Git ignore rules
├── CLASSIFIER.ipynb             # Main notebook
└── README.md                    # Project documentation
```

---

## 🛠️ Installation
1. **Clone the repository:**
   ```bash
   git clone <https://github.com/Sampavi01/PyTorch-PlantHealthAI.git>
   cd CNN
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Download the PlantVillage dataset** and place it in the `PlantVillage/` folder.

---

## 📚 Usage
- **Train the model:**
  Run the notebook `CLASSIFIER.ipynb` step by step.
- **Visualize results:**
  - Learning curves and Grad-CAM heatmaps are generated automatically.
- **Inference:**
  Use the provided functions to predict new images.

---

## 🧠 Model
- **Architecture:** Custom CNN (LeafNet)
- **Framework:** PyTorch
- **Input:** Leaf images (RGB)
- **Output:** Disease class label


---

## 🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---


## 🌱 Acknowledgements
- [PlantVillage Dataset](https://www.kaggle.com/datasets/emmarex/plantdisease)
- PyTorch, scikit-learn, and open-source contributors

---

> Made with ❤️ for plant health and AI research.
