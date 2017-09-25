Welcome to the Accuracy-of-Iris-Data-classification-using-Linear-Regression-and-K-fold-CV wiki!

__Abstract-- For the given Iris data set, our aim is to find the classification accuracy of Linear Regression using K-fold Validation. Depending on the given attributes of the flower the classification method should be able to regress the test data into three classes of IRIS flower i.e. Iris- Setosa, Iris-versicolor, Iris-virginica using the linear regression on the training set. The validation method used to find the accuracy of this classification is K-fold Cross Validation The value of K should be justifiable for the given set of data.__ 

### **Introduction**
The Iris data is available on the following URL “http://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data”. This data is classified into 3 related species of Iris flower. The classification is done using variation in same attributes of distinct IRIS species. Each specie is sampled for 50 observations. Using Linear Regression and K- fold cross validation on these attributes we find the accuracy for this model. The accuracy will suggest whether the model that we have trained can be used for correct classification of test data these species if only the attributes of the flower are provided. 

### Why Linear Regression?
Linear Regression is a statistical data analysis technique which determine the extent to which there is a linear relationship between a dependent variable and one or more independent variable [1].  Here, we assume that the attributes of the flower are independent of each other and we try to build a linear relationship between the attributes and specie. 
K-fold Cross Validation
We use K-fold cross validation when we have enough data to be divided into testing and training data set. We divide the data into K sets and thereby use K-1 data sets as training data and K¬¬¬¬¬¬th set for testing. The value of K should be analyzed such that the 2 sets (Test, Training) does not overfit or underfit the validation. Overfitting means the training data is much larger than the testing data while underfit means test data is huge than the training data. Both the cases hit accuracy of the model badly. As we increase the size of the perturbation the stability is less likely to hold we expect stability to hold more in 20-fold data than in 10-fold data.[2]


### **Accuracy for the model**
The accuracy for the model is determined based on True Positives(TP), True Negatives(TN), False Positives(FP) and False Negatives(FN) for each specie. We calculate the value of dependent variable of test data set upon the given attributes and categorize the result as TP, TN, FP, FN when compared to actual value of dependent variable in the Test Data set. The accuracy for each specie is calculated:
 Accuracy=TP+TN/(TP_TN_FN+FP)   
The average Accuracy for each class after K fold cross validation: 
	Accuracy=(TP+TN/(TP_TN_FN+FP))/15
The total average accuracy for the complete model is accuracy of all the True Positives(TP), True Negatives(TN), False Positives(FP) and False Negatives(FN) for all specie.


### Why is K=15 justified for K-fold CV?
The value of K is chosen as 15 for this cross validation. It is generally advised to use the greater value of K such that accuracy of the model can be judged accurately without overfitting or underfitting the model.  The greater will be the value K more data will be used for training than testing. Here if we choose the value of K as 4. It would imply that each set contains 38 samples and hence all the sample of one complete specie will end up being in testing data set without the model being trained to classify the data. This would lead to inefficient training and inadequate analysis of the model. Hence, we select the value of K as 15 such that 93% of the data is used for training the model and rest 7% of the data is used for validation.

 
### Data set shuffle before performing 15-fold cross validation
Cross Validation methods implies elements of randomness. [3] The given dataset is arranged in the sequence of species with 50 samples in each specie. If we do not shuffle the data, no matter what value of K we choose for cross validation: the test data in most cases will contain data from only one class and hence will provide inaccurate accuracy results.                     For example: our data contains 3 species and 50 samples if we choose k value very large as 15. K-1 sets in this case 14 will be used for training will contain all the samples from first 2 species and only half samples of last specie as test. Hence, we will not be able to test the accuracy of the model. Hence it is better to shuffle the model before cross validation.


### **Results and conclusion**
The model was analyzed for both shuffle and non-shuffled data sets. 
Non-Shuffled data: 
K=15
Average accuracy for Iris-setosa: 93.100%
Average accuracy for Iris-versicolor: 96.97%
Average accuracy for Iris-Virginica: 90.073%
 
The overall accuracy was: 85.106%  
 
Shuffled data: 
K=15
Average accuracy for Iris-setosa: 100%
Average accuracy for Iris-versicolor: 97.93%
Average accuracy for Iris-Virginica: 97.93%
 
The overall accuracy was: 97.7

### **Conclusion**
The Model worked better when the data was shuffled before CV and Linear regression were performed on the data. There is a marginal difference of 12% in the accuracy. 
Limitation
All though there are various advantages of using linear regression. It also has it sheer of limitations.[4] 
1.	All the species should be Mutually Exclusive. 
2.	Each sample should belong to only one specie.
3.	The problem decomposes to n binary problems where n is the number of species
4.	This model works poorly on non-linear data sets
5.	As the number of independent variables increases the number of planes also increases. 


**
### **References**
1.	https://www.statisticallysignificantconsulting.com/RegressionAnalysis.htm
2.	http://robotics.stanford.edu/~ronnyk/accEst.pdf
3.	https://stats.stackexchange.com/questions/100688/why-do-the-results-in-cross-validation-changes-whenever-i-shuffle-my-training-da
4.	Data Mining and machine learning class notes

