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
For this step I used the code for CoreNLP, as it provided more accurate parts of speech, and it provided lemmaization, were the WordNet code did not seem to do lemmaization. The code retrieves the word token, the lemmaized word, and returns a count of all the words in the abstract. The first image shows more of the code, while the second image shows the count in the output after running it, and the third image shows the count and a sample of the tokenization and lemmaization. [CoreNLP Code](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Lab_1/src/main/java/posMain.java)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/modified%20CoreNLP%20code.jpg)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/tokenization%20code.jpg)
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/Screenshots/Lab_1/tokenized%20data.jpg)