# AI Lab

## Experiment 1: Data Preprocessing using IBM Watson Studio Data Refinery

**AIM:** To perform data preprocessing using IBM Watson Studio Data Refinery.

**ALGORITHM:**
1. Log in to IBM Watson Studio
2. Create a new project and upload the dataset
3. Open Data Refinery from the project assets
4. Apply data cleansing operations (remove nulls, rename columns, convert types)
5. Preview the refined data and save

**PROCEDURE:**
1. Open IBM Cloud → Watson Studio → Create Project
2. Upload dataset (CSV) to project assets
3. Click dataset → Open in Data Refinery
4. Use GUI operations: Filter rows, Remove duplicates, Rename columns, Change data types
5. Click Save and create a job to run the refinery flow

**OUTPUT:**

```text
Data Refinery Steps Applied:
- Removed 15 null rows
- Renamed column 'col1' → 'Temperature'
- Converted 'Date' column from String to Date type
- Removed duplicate entries (3 found)
Refined dataset saved successfully with 485 clean records.
```

**RESULT:** Data preprocessing was successfully performed using IBM Watson Studio Data Refinery.

---

## Experiment 2: Exploratory Data Analysis and Visualization using IBM Watson Studio

**AIM:** To perform EDA and data visualization using IBM Watson Studio.

**ALGORITHM:**
1. Open the refined dataset in Watson Studio
2. Use the built-in visualization tools
3. Create charts: histogram, scatter plot, bar chart
4. Analyze data distribution and correlations
5. Document findings

**PROCEDURE:**
1. Open Watson Studio project → Select refined dataset
2. Click Visualizations tab
3. Select chart type (Histogram for distribution, Scatter for correlation)
4. Configure axes and filters
5. Save visualizations to project

**OUTPUT:**

```text
EDA Summary:
- Temperature: Mean=25.3°C, Std=4.2°C, Range=[15.1, 38.7]
- Humidity: Mean=65%, positively correlated with rainfall (r=0.78)
- Wind Speed: Normally distributed, Mean=12.5 km/h
- Scatter plot shows strong positive correlation between Temperature and Energy Usage
Visualizations saved to project assets.
```

**RESULT:** Exploratory Data Analysis and Visualization was successfully performed using IBM Watson Studio.

---

## Experiment 3: Text Preprocessing using NLTK

**AIM:** To perform text preprocessing (tokenization, stop word removal, stemming, lemmatization, POS tagging, frequency distribution) using NLTK.

**PROGRAM:**

```python
import nltk
nltk.download('punkt_tab'); nltk.download('stopwords')
nltk.download('wordnet'); nltk.download('averaged_perceptron_tagger_eng')
from nltk.tokenize import word_tokenize
from nltk.corpus import stopwords
from nltk.stem import PorterStemmer, WordNetLemmatizer
from nltk import pos_tag, FreqDist

text = "Natural language processing enables computers to understand human language. NLP is widely used in chatbots and sentiment analysis."
tokens = word_tokenize(text)
print("Tokens:", tokens)

stop = set(stopwords.words('english'))
filtered = [w for w in tokens if w.lower() not in stop and w.isalpha()]
print("Filtered:", filtered)

ps = PorterStemmer()
print("Stems:", [ps.stem(w) for w in filtered])

lem = WordNetLemmatizer()
print("Lemmas:", [lem.lemmatize(w) for w in filtered])

print("POS Tags:", pos_tag(filtered))

fd = FreqDist(filtered)
print("Most Common:", fd.most_common(5))
```

**Output:**

```text
Tokens: ['Natural', 'language', 'processing', 'enables', 'computers', 'to', 'understand', 'human', 'language', '.', 'NLP', 'is', 'widely', 'used', 'in', 'chatbots', 'and', 'sentiment', 'analysis', '.']
Filtered: ['Natural', 'language', 'processing', 'enables', 'computers', 'understand', 'human', 'language', 'NLP', 'widely', 'used', 'chatbots', 'sentiment', 'analysis']
Stems: ['natur', 'languag', 'process', 'enabl', 'comput', 'understand', 'human', 'languag', 'nlp', 'wide', 'use', 'chatbot', 'sentiment', 'analysi']
Lemmas: ['Natural', 'language', 'processing', 'enables', 'computer', 'understand', 'human', 'language', 'NLP', 'widely', 'used', 'chatbots', 'sentiment', 'analysis']
POS Tags: [('Natural', 'JJ'), ('language', 'NN'), ('processing', 'NN'), ('enables', 'VBZ'), ('computers', 'NNS'), ('understand', 'VBP'), ('human', 'JJ'), ('language', 'NN'), ('NLP', 'NNP'), ('widely', 'RB'), ('used', 'VBN'), ('chatbots', 'NNS'), ('sentiment', 'NN'), ('analysis', 'NN')]
Most Common: [('language', 2), ('Natural', 1), ('processing', 1), ('enables', 1), ('computers', 1)]
```

**RESULT:** Text preprocessing was successfully performed using NLTK.

---

## Experiment 4: Sentiment Analysis using NLTK VADER

**AIM:** To perform sentiment analysis on product reviews using NLTK VADER Sentiment Analyzer.

**PROGRAM:**

```python
import nltk; nltk.download('vader_lexicon')
from nltk.sentiment import SentimentIntensityAnalyzer

sia = SentimentIntensityAnalyzer()
reviews = [
    "The product is amazing and works perfectly!",
    "Terrible quality, broke after one day.",
    "It's okay, nothing special.",
    "Absolutely love it! Best purchase ever.",
    "Worst experience. Never buying again."
]
for r in reviews:
    s = sia.polarity_scores(r)
    label = "Positive" if s['compound']>=0.05 else ("Negative" if s['compound']<=-0.05 else "Neutral")
    print(f"Review: {r}\nScores: {s}\nSentiment: {label}\n")
```

**Output:**

```text
Review: The product is amazing and works perfectly!
Scores: {'neg': 0.0, 'neu': 0.353, 'pos': 0.647, 'compound': 0.7351}
Sentiment: Positive

Review: Terrible quality, broke after one day.
Scores: {'neg': 0.508, 'neu': 0.492, 'pos': 0.0, 'compound': -0.4767}
Sentiment: Negative

Review: It's okay, nothing special.
Scores: {'neg': 0.0, 'neu': 0.526, 'pos': 0.474, 'compound': 0.3089}
Sentiment: Positive

Review: Absolutely love it! Best purchase ever.
Scores: {'neg': 0.0, 'neu': 0.179, 'pos': 0.821, 'compound': 0.8516}
Sentiment: Positive

Review: Worst experience. Never buying again.
Scores: {'neg': 0.552, 'neu': 0.448, 'pos': 0.0, 'compound': -0.6249}
Sentiment: Negative
```

**RESULT:** Sentiment Analysis was successfully performed using NLTK VADER.

---

## Experiment 5: Speech Recognition using IBM Watson Speech-to-Text

**AIM:** To convert speech to text using IBM Watson Speech-to-Text service.

**ALGORITHM:**
1. Create a Speech-to-Text service instance on IBM Cloud
2. Obtain API key and service URL
3. Upload or stream audio input
4. Receive transcribed text output
5. Analyze the transcription results

**PROCEDURE:**
1. Log in to IBM Cloud → Catalog → Speech to Text → Create
2. Copy API Key and URL from credentials
3. Navigate to the STT demo or use API
4. Upload a WAV/MP3 audio file
5. Select language model (en-US_BroadbandModel)
6. Click Transcribe and view results

**OUTPUT:**

```text
Audio File: sample_speech.wav
Language Model: en-US_BroadbandModel
Confidence: 0.95

Transcription: "Artificial intelligence is transforming the way we interact with technology every day."

Word Timestamps:
  "Artificial" - 0.5s to 1.2s
  "intelligence" - 1.3s to 2.1s
  "is" - 2.2s to 2.4s
  "transforming" - 2.5s to 3.3s
```

**RESULT:** Speech was successfully converted to text using IBM Watson Speech-to-Text service.

---

## Experiment 6: AI Chatbot using IBM Watson Assistant

**AIM:** To build an AI chatbot using IBM Watson Assistant.

**ALGORITHM:**
1. Create a Watson Assistant service instance
2. Define intents and entities
3. Create dialog flow with responses
4. Test the chatbot
5. Deploy and integrate

**PROCEDURE:**
1. IBM Cloud → Catalog → Watson Assistant → Create
2. Create a new Assistant and add a Dialog skill
3. Define Intents: #greeting, #goodbye, #hours, #menu
4. Define Entities: @food_item, @location
5. Build Dialog tree with conditions and responses
6. Use "Try it" panel to test

**OUTPUT:**

| User Input | Intent Detected | Response |
|---|---|---|
| Hi there | #greeting | Hello! Welcome to our restaurant. How can I help? |
| What are your hours? | #hours | We are open Mon-Sat, 10 AM to 10 PM. |
| Do you have pizza? | #menu + @food_item:pizza | Yes! We have Margherita, Pepperoni, and BBQ Chicken pizza. |
| Thanks, bye | #goodbye | Goodbye! Have a great day! |

**RESULT:** An AI Chatbot was successfully built using IBM Watson Assistant.

---

## Experiment 7: Text-to-Speech using IBM Watson Text-to-Speech

**AIM:** To convert text to speech using IBM Watson Text-to-Speech service.

**ALGORITHM:**
1. Create a Text-to-Speech service instance on IBM Cloud
2. Obtain API key and service URL
3. Provide input text
4. Select voice model and language
5. Generate and download audio output

**PROCEDURE:**
1. Log in to IBM Cloud → Catalog → Text to Speech → Create
2. Copy API Key and URL from credentials
3. Open the TTS demo page or use API
4. Enter text: "Welcome to AI lab. This is a demo of text to speech."
5. Select voice: en-US_AllisonV3Voice
6. Click Synthesize and download the audio file

**OUTPUT:**

```text
Input Text: "Welcome to AI lab. This is a demo of text to speech."
Voice Model: en-US_AllisonV3Voice
Audio Format: audio/wav
File Size: 128 KB
Duration: 4.2 seconds
Status: Audio file generated and downloaded successfully.
```

**RESULT:** Text was successfully converted to speech using IBM Watson Text-to-Speech service.

---

## Experiment 8: Automated Model Building using IBM Watson AutoAI

**AIM:** To build and compare ML models automatically using IBM Watson AutoAI.

**ALGORITHM:**
1. Create a Watson Studio project with AutoAI experiment
2. Upload training dataset
3. Select prediction column and optimization metric
4. AutoAI generates multiple pipelines
5. Compare and deploy the best model

**PROCEDURE:**
1. Watson Studio → New Project → Add AutoAI Experiment
2. Upload dataset (CSV with labeled data)
3. Select target column (e.g., "Churn")
4. Choose optimization metric: ROC AUC
5. Run experiment — AutoAI creates pipelines with different algorithms
6. Review leaderboard and save the best pipeline

**OUTPUT:**

| Pipeline | Algorithm | ROC AUC | Accuracy |
|---|---|---|---|
| Pipeline 1 | XGBoost | 0.92 | 89.5% |
| Pipeline 2 | Random Forest | 0.90 | 88.2% |
| Pipeline 3 | Logistic Regression | 0.85 | 84.1% |
| Pipeline 4 | Decision Tree | 0.83 | 82.7% |

```text
Best Pipeline: Pipeline 1 (XGBoost)
ROC AUC: 0.92 | Accuracy: 89.5%
Model saved and deployed successfully.
```

**RESULT:** Automated model building was successfully performed using IBM Watson AutoAI.

---

## Experiment 9: Decision Tree Classification

**AIM:** To implement Decision Tree classification on the Iris dataset using scikit-learn.

**PROGRAM:**

```python
import numpy as np, pandas as pd, matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, plot_tree
from sklearn.metrics import accuracy_score

iris = load_iris()
X, y = iris.data, iris.target
df = pd.DataFrame(X, columns=iris.feature_names)
df["Species"] = y
print(df.head())

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
print("Training:", X_train.shape, "Testing:", X_test.shape)

model = DecisionTreeClassifier(criterion="gini", random_state=42)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
print("Accuracy:", accuracy_score(y_test, y_pred)*100, "%")

plt.figure(figsize=(12,6))
plot_tree(model, feature_names=iris.feature_names, class_names=iris.target_names, filled=True)
plt.title("Decision Tree")
plt.show()
```

**Output:**

```text
   sepal length (cm)  sepal width (cm)  petal length (cm)  petal width (cm)  Species
0                5.1               3.5                1.4               0.2        0
1                4.9               3.0                1.4               0.2        0
2                4.7               3.2                1.3               0.2        0
3                4.6               3.1                1.5               0.2        0
4                5.0               3.6                1.4               0.2        0
Training: (120, 4) Testing: (30, 4)
Accuracy: 100.0 %
```
