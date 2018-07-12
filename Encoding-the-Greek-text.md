For the respective sections of the EpiDoc Guidelines see [here](http://www.stoa.org/epidoc/gl/latest/app-alltrans.html) 

The points that need to be expressly clarified in addition to the general EpiDoc practice according to the paticular needs of the Telamon project are the following.

## 1. Tokenising and lemmatising

Every single word form in the Greek original text except the personal names and the place names needs to be tokenised. 
This is done with the `<w>` tag (where "w" stands for "word"). For example:

`<w>ἡγεμονεύοντος</w>`

Tokenisation enables EFES to establish word borders in the Greek text of the inscription and to treat each word form as a distinct and separate string of characters.  

To every `<w>` tag, then, the attribute _@lemma_ is added containing as its value the main dictionary form of the word. For example:

`<w lemma="ἡγεμονεύω">ἡγεμονεύοντος</w>`

Lemmatisation enables EFES to perform searches not only for strings of word forms, but also of all the occurrences of a word's different forms. It also enables the creation of lexical indexes and lists. This is obviously of relevance for all the words that have a meaning of their own and which could be objects of interest and research for the users of the Telamon site. 
This is less so for the functional words in the inscriptions (prepositions, articles, conjuctions etc.) the inclusion of which in word lists would create unnecessary noise in the information retrieved by the user. This is why, certain words need to be tokenised but not lemmatised. They are enumerated in a stop list in `*.docx` format that comes with the current fork of EFES.  

