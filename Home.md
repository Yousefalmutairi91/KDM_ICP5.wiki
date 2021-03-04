Welcome to the KDM_ICP5 wiki!



## a. Description about the ICP
Creating 5 separate text files and implementing the following tasks:

* Find out the top10 TF-IDF words for the above input
* Find out the top10 TF-IDF words for the lemmatized input
* Find out the top10TF-IDF words for the n-gram based input

## b. Objective 
The objective of this ICP is to compute a weight to each word which signifies the importance of the word in the document and corpus.


## c. Design/ implementation (include screenshots with explanations)


(1) :  I have installed all the necessary libraries and created 5 text data files. 

![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%201.png)


(2) : After I split the data, I create my own dictionary by using _"dict.fromkeys"_ and get the data from the given sequence of texts. Also, I used the "stopwords" function to ignored unuseful words.

![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%202.png)


(3) : I compute "_tf_" function to show us the ratio of the number of times the word appears in a document.
![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%203.png)


(4) : I used _"IDF"_ function to see that the words that are rare have higher IDF values compared to the words that are more common.
![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%204.png)

(5) : Limmtized the text and splitted it.
![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%205.png)

-
![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%206.png)

-
![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%207.png)

-
![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%208.png)

-
![](https://github.com/Yousefalmutairi91/KDM_ICP5/blob/main/screenshots/Screen%20Shot%209.png)

## d. Video link
[https://drive.google.com/file/d/1PQQ717CGXvDNYDP3sXPUUmg8aTCspek2/view?usp=sharing](https://drive.google.com/file/d/1PQQ717CGXvDNYDP3sXPUUmg8aTCspek2/view?usp=sharing)

## e. Conclusion

_**ii. What challenges you have faced?**_
I believe that how to implement the "TF-IDF" is the most challenging I faced in this ICP.
