# 🛒 Amazon Product Price Intelligence – The Price Is Right

An end-to-end Machine Learning project that predicts Amazon product prices using product titles, descriptions, and categories.

## 📌 Problem Statement

Estimating product prices based on product information is challenging because prices depend on several factors, including product category, specifications, and descriptions.

## 💡 Our Solution

Developed an end-to-end price prediction system that experiments with traditional machine learning, neural networks, and Large Language Models. The project also includes QLoRA fine-tuning and an interactive Gradio application.

## ✨ Key Features

- **Product Price Prediction:** Predicts estimated prices using product information.
- **Traditional ML Models:** Experiments with regression algorithms.
- **Neural Networks:** Uses a PyTorch-based neural network for price prediction.
- **Base LLM:** Evaluates a pre-trained Qwen language model.
- **QLoRA Fine-tuning:** Fine-tunes an LLM using parameter-efficient techniques.
- **Model Evaluation:** Compares different approaches using MAE, RMSE, and R².
- **Similar Product Retrieval:** Finds similar products using TF-IDF and cosine similarity.
- **Interactive Web App:** Provides a user-friendly interface using Gradio.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | PyTorch |
| LLM | Hugging Face Transformers, Qwen |
| Fine-tuning | PEFT, QLoRA, BitsAndBytes |
| Feature Engineering | TF-IDF, One-Hot Encoding, Truncated SVD |
| Model Evaluation | MAE, RMSE, R² |
| Web Application | Gradio |
| Visualization | Matplotlib, Seaborn |

## 📂 Project Structure

```text
amazon-product-price-intelligence/
│
├── notebooks/
│   ├── 01_data_curation.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_traditional_ml.ipynb
│   ├── 04_neural_network.ipynb
│   ├── 05_base_llm.ipynb
│   ├── 06_qlora_finetuning.ipynb
│   ├── 07_model_evaluation.ipynb
│   └── 08_gradio_app.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 📊 Dataset

**Dataset:** [ed-donner/items_lite](https://huggingface.co/datasets/ed-donner/items_lite)

A lightweight Amazon product dataset containing product titles, categories, descriptions, and prices.

## 🔄 Project Workflow

1. Data Curation and Cleaning
2. Preprocessing and Feature Engineering
3. Traditional Machine Learning Models
4. Neural Network Training
5. Base LLM Price Prediction
6. QLoRA Fine-tuning
7. Model Evaluation and Comparison
8. Interactive Gradio Application

## 🚀 Running the Project

1. Clone this repository.
2. Open the notebooks using Google Colab.
3. Run the notebooks sequentially from 01 to 08.
4. Download the dataset and generate the required model artifacts by following the notebooks.
5. Launch the Gradio application using Notebook 08.

## 📈 Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Actual evaluation results will be documented after running the complete evaluation pipeline.

## 🔮 Future Improvements

- Improve model accuracy and generalization.
- Add more product attributes.
- Improve price prediction explainability.
- Deploy the application on a persistent hosting platform.

## ⚠️ Disclaimer

Predicted prices are estimates based on the historical training dataset. They do not represent current or live Amazon selling prices.

## 👩‍💻 Author

Developed as an end-to-end Machine Learning and LLM engineering portfolio project.
