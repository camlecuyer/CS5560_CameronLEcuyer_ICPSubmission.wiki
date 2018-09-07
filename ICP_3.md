In ICP 3, we began using the more advanced tools for language processing.

[ICP 3 Code](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/tree/master/ICP_3)

SparkOpenIE - We use this tool to identify triples in the text document we are processing.

This image shows the execution of the OpenIE code, and shows some of the output.
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/ICP_3/Results/SparkOpenIE%20exec.jpg)

In the OpenIE execution, the system processes the text, and looks for the subject, predicate, and object triples, and displays the various triples of each sentence in the output. My first two executions seemed to have too much text for the output window, resulting in some of the information being cutoff. With the triple, the system also outputs the probability that the S,P,O triple is correct. One of the results of the SPO triple are the words (experience, is in, diagnosis of allergic diseases), it identifies "experience" as a subject, "is in" as the predicate, and "diagnosis of allergic diseases" as the object.  
[SparkOpenIE Output](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/tree/master/ICP_3/SparkOpenIEResults)

WordNet - This tool is used to identify what part of speech the word is, and it then looks up synonyms for the word.

This image shows the part of speech look up and some of the code.
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/ICP_3/Results/WordNet%20exec.jpg)

This image shows the synonym of the words after the part of speech look up.
![](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/blob/master/ICP_3/Results/WordNet%20exec%20lower%20half.jpg)

In the WordNet code, the system looks at each word in the document, and classifies the words as what part of speech the word is. With the part of speech knowledge, the correct synonym can be looked up by the second part of the code. In the example in the image, Wordnet identified study as a noun, and research as a verb, as such, when it looked for synonyms, it looked for synonyms for the noun study and the verb research. The results for study where synonyms like anteroom, chamber, and applied science. The results for research were, calculation, compute, and analysis.  
[WordNet Output](https://github.com/camlecuyer/CS5560_CameronLEcuyer_ICPSubmission/tree/master/ICP_3/WordNetResults)