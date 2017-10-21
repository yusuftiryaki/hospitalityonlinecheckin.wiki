# 3. RESULTS
15% of the data set was allocated as a test set and this data was never used during the training phase. Performance results were obtained by giving these test data as input to the trained models. The results of the DNN model showed better results both during training and during the test, and it was able to explain at an acceptable level the likelihood of online check-in usage of hotel guests.
## 3.1. Random Forest Model Scores
As represented at Figure 11 - RF Validation AUC and Table 7 - RF  Validation Metrics validation scores of Random Forest model is a good candidate to predict the likelihood of online hotel check-in. AUC score is 0.81 which is appreciated as a Good model by the industrial standards. However, it is not as skilled as DNN to convergence the soft edges of the domain.

![](https://github.com/yusuftiryaki/hospitalityonlinecheckin/blob/master/img/Figure%2011%20-%20RF%20Validation%20AUC.PNG)

![](https://github.com/yusuftiryaki/hospitalityonlinecheckin/blob/master/img/Table%208%20-%20RF%20Validation%20Metrics.PNG)

![](https://github.com/yusuftiryaki/hospitalityonlinecheckin/blob/master/img/Table%209%20-%20RF%20Validation%20Confusion%20Matrix.PNG)

## 3.2. DNN Model Scores
The AUC score on the test set of the DNN model was 0.84 (Table 10 - DNN Validation Scores). When evaluated together with confusion matrix metrics (Table 11 - DNN Validation Confusion Matrix), it was concluded that the performance in predicting was sufficiently accurate and robust to be used in decision support systems.

![](https://github.com/yusuftiryaki/hospitalityonlinecheckin/blob/master/img/Figure%2012%20-%20DNN%20Validation%20AUC.PNG)

![](https://github.com/yusuftiryaki/hospitalityonlinecheckin/blob/master/img/Table%2010%20-%20DNN%20Validation%20Scores.PNG)
![](https://github.com/yusuftiryaki/hospitalityonlinecheckin/blob/master/img/Table%2011%20-%20DNN%20Validation%20Confusion%20Matrix.PNG)