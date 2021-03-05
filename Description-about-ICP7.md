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

**Solution:** Initially, with the help of BeautifulSoup library we imported all of the data which was given on the url mentioned in the question. We used different steps from Natural language processing viz., tokenization, part of speech tagging, stemming, lemmatization, trigrams for characters as well as words and named entity recognition. As the data was huge I ran a program for first 20 lines from the dataset. Below are the attached screenshots for the outputs.

![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP7/Screenshots/ICP7_Program2.png)  
![](https://github.com/kabmkb/Python-DeepLearning/blob/main/ICP7/Screenshots/ICP7_Program2%20(2).png)

**Video link:** [ICP7](https://youtu.be/INR-qnZzrW0)

**Conclusion:** I learnt about NLP, NLTK library. Steps involved in the Natural language processing viz., tokenization, part of speech tagging, stemming, lemmatization, N-grams and named entity recognition. Text classification steps 1. Dataset preparation 2. Feature engineering (TFIDF features as vector), 3. Model building and then evaluating the model.