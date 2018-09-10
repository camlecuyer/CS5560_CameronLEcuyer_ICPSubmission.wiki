Name: Cameron L'Ecuyer  
Class ID: 5  
Email: cjlth5@mail.umkc.edu  
Professor: Mayanka ChandraShekar  
[MyGitHub](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission)

# Objective
Run basic natural language processing (NLP) and word validation, with statistics for both, on document abstracts, as part of our semester project for our knowledge, discovery, and management class.

# Features
* Retrieval of ten abstracts using code
* Basic NLP tokenization and lemmatization of the abstracts
* Word validation and medical word validation

# Steps
## Step 1 - Retrieve the Abstracts
The abstracts are retrieved using code provided by the teacher. However, I modified the fourth part of the abstract retrieval to make it more complete and efficient, my code is below. [Full Code](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/RetrieveAbstract/src/pubmedabstract/XMLReaderForAbstracts4.java)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/modified%20retrieval%20code.jpg)

## Step 2 - Tokenization and Lemmatization
For this step I used the code for CoreNLP, as it provided more accurate parts of speech, and it provided lemmaization, were the WordNet code did not seem to do lemmatization. The code retrieves the word token, the lemmatized word, and returns a count of all the words in the abstract. The first image shows more of the code, while the second image shows the count in the output after running it, and the third image shows the count and a sample of the tokenization and lemmatization. [CoreNLP Code](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Lab_1/src/main/java/posMain.java)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/modified%20CoreNLP%20code.jpg)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/tokenization%20code.jpg)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/tokenized%20data.jpg)

## Step 3 - Count the Nouns and Verbs
From the tokenized and lemmaized data, I ran another piece of code that looked through the data and retrieved and counted any noun or verb. It then saved the counts and the list of unique nouns and verbs to a file. The following image shows the code for that process. [Full code](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Lab_1/src/main/java/posCompact.java)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/noun%20and%20verb%20count%20code.jpg)

## Step 4 - Valid the Words and Medical Words
For this part, both pieces used the data generated from the tokenization and lemmatization of the abstracts. The code for word validation reads the file into a piece of modified WordNet code, and then it counts the number of words that WordNet recognizes. The first image shows the WordNet code, and the second image shows a sample of the output from the code. [Modified WordNet code](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Lab_1/src/main/scala/WordNetSpark.scala)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/modified%20wordnet%20code.jpg)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/counting%20wordnet%20words.jpg)

For the medical word count, I used Bio-NLP, as it provided the classification data as well. I modified the provided code to ignore the title and abstract from the HTTP GET, parse the tab separated data, save medical words and their classification to a file, and count the number of medical words. The first image shows the modified Bio-NLP code, and the second shows the counting results. [Modified Bio-NLP code](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Lab_1/src/main/java/RESTClientGet.java)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/modified%20bioNLP%20code.jpg)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/medical%20word%20count.jpg)