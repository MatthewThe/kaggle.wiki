Welcome to the kaggle wiki!

### 23 July 2015
* MT: Added validation fractions in the `/data` directory
* MT: First tests with SVM give the following results:
  ```
#Passengers 713
Survived 267
Deceased 446

Linear SVM
Correctly predicted: 134
Incorrectly predicted: 44

RBF SVM
Correctly predicted: 118
Incorrectly predicted: 60
  ```
* Leaving out the age feature (which has missing values, which I "solved" by setting it to 25 by default) results in the same performance for RBF vs. Linear SVM.

### Meeting 14 July

Tasks for next week:

1. Naive Bayes (Wenjing)
2. SVM (Matthew)
3. Feature discovery (Mauricio)
4. Random forest / decision trees (Carlos)