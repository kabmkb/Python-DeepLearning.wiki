**Description:** This ICP7 is based on the library viz., nltk. It focuses on how to do tokenization, parts of speech tags, stemming, lemmatization, named entity recognition on the data which was given on the url in the question 2. Also used tfidf vectorizer to use bigrams and see how the accuracy changes.

**Objective:** To learn about Natural language processing and steps for the same viz., tokenization, pos tagging, stemmin, lemmatization, named entity recognition and n-gram. Text classification steps: dataset preparation, feature engineering, model building and then evaluating.

**Program 1:** . Change the classifier in the given source code to
a.  SVM and see how accuracy changes
b. Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))
c. Set tfidf vectorizer argument to use stop_words='english' and see how accuracy changes

**Solution:** We've imported data from the datasets of sklearn, used tfidf vectorizer then built a svm model and checked it's accuracy. In 1.b used bigrams to see how the accuracy changes. In 1.c we used stop_words which stopped the repeated words from the dataset and considered only the rare words, built model on that basis and checked it's accuracy. Outputs are given as below:

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP7/Screenshots/ICP7_Program1.png)


**Program 2:**
2. Extract the following web URL text using BeautifulSoup and save the result in a file “input.txt”. Apply the following on the “input.txt” file 
https://en.wikipedia.org/wiki/Google

•	Tokenization
•	POS
•	Stemming
•	Lemmatization 
•	Trigram
•	Named Entity Recognition

**Solution:**

**Video link**

**Conclusion:**