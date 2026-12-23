# Lecture Summarizer with Deep Learning

A deep learning-based lecture summarization system that automatically converts lecture videos, audio recordings, and transcripts into concise, meaningful summaries.

The project explores and compares multiple neural network architectures for abstractive and extractive text summarization.

## Project Overview

Long academic lectures can be difficult and time-consuming to review. This project aims to simplify the learning process by automatically generating summaries that capture the most important information from lecture content.

The system combines automatic speech recognition with deep learning-based summarization models.

## Features

- Lecture video and audio transcription
- Text preprocessing and tokenization
- Abstractive text summarization
- Extractive text summarization
- Multiple deep learning model architectures
- Model performance comparison
- ROUGE-L and BERTScore evaluation
- Training and validation visualization
- Google Colab integration
- Model checkpoint saving and loading

## System Workflow

```text
Lecture Video / Audio
         |
         v
  Whisper Transcription
         |
         v
   Text Preprocessing
         |
         v
 Deep Learning Models
         |
         v
   Generated Summary
         |
         v
 Performance Evaluation
```

## Models Implemented

### Abstractive Summarization

- Simple RNN
- LSTM
- GRU
- Bidirectional LSTM
- LSTM with Bahdanau Attention
- Transformer
- Pointer-Generator Network

### Extractive Summarization

- Neural Extractive Summarizer

## Technologies Used

- Python
- PyTorch
- TensorFlow
- Keras
- Hugging Face Transformers
- Faster-Whisper
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- NLTK
- Google Colab

## Dataset

The dataset consists of lecture transcripts and their corresponding reference summaries.

The preprocessing pipeline includes:

- Text cleaning
- Tokenization
- Vocabulary construction
- Sequence padding
- Training, validation, and testing splits

The dataset is divided into:

| Dataset | Percentage |
|---|---:|
| Training | 80% |
| Validation | 10% |
| Testing | 10% |

## Model Evaluation

The models are evaluated using several performance metrics:

- ROUGE-L
- BERTScore
- Training loss
- Validation loss
- Training time
- Summary length
- Vocabulary diversity
- Repetition analysis

These metrics help compare the quality and efficiency of different summarization approaches.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Ahnaf-3rd/Lecture-summarizer-with-Deep-Learning.git
```

### 2. Navigate to the Project Directory

```bash
cd Lecture-summarizer-with-Deep-Learning
```

### 3. Install Dependencies

```bash
pip install torch tensorflow numpy pandas matplotlib scikit-learn nltk rouge-score tqdm transformers accelerate bert-score faster-whisper
```

FFmpeg is also required for audio and video processing.

### 4. Run the Notebooks

Open the project notebooks in Google Colab.

Mount Google Drive, provide the required dataset, and execute the notebook cells sequentially.

A GPU runtime is recommended for model training.

## Project Workflow

1. Collect and preprocess lecture transcripts.
2. Build the vocabulary and prepare datasets.
3. Train the deep learning models.
4. Save trained model weights.
5. Generate summaries from lecture content.
6. Evaluate and compare model performance.
7. Select the best-performing model.

## Future Improvements

- Real-time lecture summarization
- Web-based user interface
- Multilingual lecture support
- Integration with online learning platforms
- Automatic key-point extraction
- Improved summarization accuracy
- Lecture-based question answering

## Contributors

- [Tanvir Shahriar](https://github.com/tanvir-shahriar-003)
- [Ahnaf Ushaid Chowdhury](https://github.com/Ahnaf-3rd)

## Acknowledgements

This project was developed as a collaborative academic project to explore the applications of deep learning in educational content summarization.