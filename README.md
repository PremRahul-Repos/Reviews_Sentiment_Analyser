Dataset:

The dataset used in this project is available on this drive:
https://drive.google.com/file/d/1E7lWpquKNbRGd0SOR9BFqQpMG0VgdIJd/view?usp=drive_link


🎬 Movie Review Sentiment Analysis using LSTM

This project implements an end-to-end sentiment analysis system that predicts whether a movie review expresses positive or negative sentiment using Deep Learning and Natural Language Processing (NLP). The model is designed to process raw text input directly and learn sentiment from linguistic context rather than relying on keyword-based rules.

📌 Project Overview

Movie reviews often contain long sentences, contextual sentiment shifts, negations (e.g., “not good”), and mixed opinions. Traditional bag-of-words approaches struggle to capture such patterns.

This project addresses these challenges using a Bidirectional LSTM-based neural network, enabling the model to understand sentiment based on word order, context, and sequence dependencies.

🧠 Model Architecture
Raw Text
   → TextVectorization
   → Embedding Layer
   → Bidirectional LSTM
   → LSTM
   → Dense (Sigmoid)
   → Sentiment Probability

🔧 Key Features

End-to-end text processing using TextVectorization

Learnable embedding layer for task-specific semantic representations

Bidirectional LSTM to capture context from both past and future words

Early stopping to prevent overfitting and improve generalization

Probability-based predictions instead of hard labels

Threshold-based detection of neutral / uncertain sentiment

Interactive user input for real-time sentiment prediction

📊 Dataset

English movie review dataset

Binary sentiment labels:

0 → Negative

1 → Positive

Trained and evaluated on datasets of up to 10,000 reviews

🚀 How to Run

Train the Model
Run the notebook cells sequentially to preprocess the data, train the LSTM model, and validate performance using early stopping.

Predict Sentiment (User Input)
The trained model accepts review text via console input and outputs sentiment along with a confidence score.

📈 Model Performance

Achieves strong validation accuracy (≈80%+) on larger datasets

Validation loss monitoring is used to identify optimal stopping points

Overfitting behavior is explicitly analyzed and controlled

🧪 Evaluation Strategy

Accuracy and validation loss tracking

Threshold-based neutral sentiment detection

Manual testing with positive, negative, and mixed reviews

⚠️ Limitations

Designed for English-only text

Supports binary sentiment classification

Not optimized for multilingual or extremely short text inputs

🔮 Future Improvements

Add an Attention mechanism

Extend to three-class sentiment classification (positive / neutral / negative)

Support multilingual sentiment analysis

Build a web interface using Streamlit

Replace LSTM with Transformer-based models

📚 Learning Outcomes

Practical NLP preprocessing workflows

Sequence modeling using LSTM networks

Overfitting diagnosis and regularization

End-to-end deep learning pipeline design

Real-world sentiment analysis considerations

🙌 Acknowledgements

TensorFlow & Keras documentation

IMDB-style movie review datasets

NLP research on sequence models

4️⃣ Why This Version Stands Out

✔ Sounds engineering-driven, not academic


✔ Clearly explains why LSTM was chosen


✔ Shows awareness of trade-offs and limitations


✔ Recruiter can understand value in 30 seconds


✔ Scales naturally to your multilingual transformer project
