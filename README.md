# Natural Language Processing Practice Programs

Welcome to the NLP Practice Programs repository! This repository contains a collection of beginner-friendly Jupyter Notebooks demonstrating various fundamental and advanced Natural Language Processing (NLP) concepts using **PyTorch** and **Hugging Face Transformers**.

## Repository Structure

The project is divided into thematic units, focusing on a clear progression from basic sequence modeling to advanced real-world applications.

### 📁 Unit 4: Text Classification & Sequence Modeling
This unit introduces text classification using various neural architectures, demonstrating how sequence complexity impacts model performance on the IMDB sentiment dataset.

- **`01_RNN_Text_Classification.ipynb`**: Implementation of a basic Recurrent Neural Network (RNN) from scratch using PyTorch to classify movie reviews. Features dropout and L2 regularization to prevent overfitting.
- **`02_LSTM_Text_Classification.ipynb`**: Builds upon the RNN concept by utilizing Long Short-Term Memory (LSTM) layers, mitigating the vanishing gradient problem for longer text sequences.
- **`03_BERT_Text_Classification.ipynb`**: Demonstrates fine-tuning a pre-trained `bert-base-uncased` transformer model for text classification, including comprehensive evaluation using Accuracy, Precision, Recall, and F1-Score.
- **`04_RoBERTa_Text_Classification.ipynb`**: Fine-tunes the robustly optimized RoBERTa model, comparing its performance metrics against standard BERT.

### 📁 Unit 5: Real-World NLP Applications
This unit moves beyond simple classification to tackle generative and extractive tasks using state-of-the-art transformer models.

- **`01_Chatbot.ipynb`**: A Neural Intent Classification chatbot built from scratch in PyTorch. Includes a custom vocabulary, embedding layer, and an interactive conversational loop.
- **`02_Question_Answering.ipynb`**: Extractive Question Answering on the SQuAD dataset using a fine-tuned `distilbert-base-cased-distilled-squad` model. Evaluated using Exact Match and F1 token overlap scores.
- **`03_Text_Summarization.ipynb`**: Abstractive summarization of CNN/DailyMail articles using the highly efficient `t5-small` text-to-text model. Evaluated using the ROUGE metric.
- **`04_Machine_Translation.ipynb`**: English-to-French machine translation utilizing the `Helsinki-NLP/opus-mt-en-fr` model. Evaluated using standard sacreBLEU scores.

## Requirements

All notebooks are designed to run locally or on platforms like Google Colab. 

To run the notebooks locally, install the required dependencies:

```bash
pip install torch transformers datasets scikit-learn matplotlib seaborn rouge-score sacrebleu nltk
```

*(Note: Every notebook includes a cell with the necessary `!pip install` commands so they can be executed seamlessly right out of the box).*

## Anti-Overfitting & Evaluation Practices

To ensure these notebooks serve as excellent examples of robust machine learning practices, several techniques are consistently applied:
- **Regularization**: Dropout layers and optimizer Weight Decay (L2 regularization) are implemented across custom PyTorch models.
- **Transfer Learning**: Rather than training massive architectures on tiny subsets (which guarantees overfitting), Unit 5 utilizes powerful pre-trained models to perform inference and fine-tuning.
- **Comprehensive Evaluation**: Every notebook calculates industry-standard metrics (Accuracy, F1, ROUGE, BLEU) and visualizes the results using Seaborn confusion matrices or side-by-side textual comparisons.

## Usage

You can navigate into either the `Unit 4` or `Unit 5` directory and start a Jupyter server:

```bash
jupyter notebook
```

Open any `.ipynb` file and execute the cells sequentially. The outputs, charts, and metrics will generate directly inline within the notebooks!
