# Level 1 - Task 4 - Sentiment Analysis

## What Was Used

### Libraries Used
- pandas
- numpy
- matplotlib.pyplot
- seaborn
- re
- nltk - stopwords, WordNetLemmatizer
- sklearn.model_selection - train_test_split
- sklearn.feature_extraction.text - TfidfVectorizer
- sklearn.naive_bayes - MultinomialNB
- sklearn.linear_model - LogisticRegression
- sklearn.metrics - accuracy_score, classification_report, confusion_matrix, precision_recall_fscore_support
- wordcloud - WordCloud

### Dataset Used
- twitter_training.csv
- pd.read_csv('twitter_training.csv', header=None, names=cols)
- cols = ['id', 'entity', 'sentiment', 'text']
- Shape after cleaning: (57485, 4)

### Data Cleaning Used
- df.isnull().sum()
- df.dropna(subset=['text', 'sentiment'])
- df[df.sentiment.isin(['Positive', 'Negative', 'Neutral'])]
- df.drop_duplicates(subset=['text', 'sentiment'])
- Sentiment counts: Negative - 21237, Positive - 19138, Neutral - 17110

### Text Cleaning Used
- preprocess_text(text)
- Lowercase, removed URLs, mentions and hashtags, removed punctuation and numbers
- Tokenization, removed stopwords, lemmatization
- New column: clean_text

### TF-IDF Used
- TfidfVectorizer(max_features=5000, ngram_range=(1, 2))
- train_test_split(test_size=0.2, random_state=42, stratify=df['sentiment'])
- Train shape: (45901, 5000)
- Test shape: (11501, 5000)

### Models Used
- MultinomialNB(alpha=1.0)
- LogisticRegression(max_iter=1000, solver='lbfgs', multi_class='auto', n_jobs=-1)

### Evaluation Used
- accuracy_score
- classification_report
- confusion_matrix
- precision_recall_fscore_support
- Confusion Matrix plotted with sns.heatmap
