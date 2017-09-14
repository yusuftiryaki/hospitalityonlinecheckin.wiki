# 2. APPLICATION
Two kinds of models were developed using the decision tree (Random Forest) and artificial neural network (DNN) while the hotel guest online check-in proximity estimation system was developed. The developed models were tested with samples that were never seen by the system and statistical consistency was examined. As a result of the model development and evaluation stages, the more successful DNN model has been used in the web service module to provide online prediction service.
## 2.1. About Data
The data used during the study were compiled from an online check-in service database, which is currently piloted. This database contains the details of all bookings made by the hotel, the specific demographic information of the guests and whether they use the online check-in system. The data are for a single hotel and include transactions made between August 2016 and April 2017. The dataset contains 2251 labeled rows with 18 attributes. The dependent attribute of the dataset is “OnlineCheckin” with the type binary(0,1). Most of the independent attributes introduce details of booking: “BookingDate”, “ArrivalDate”, “Nights”, “RoomType”, “AdultCount” features of booking is included in dataset and used by the model. “EmailDomain”, “Gender”, “CountryCode” are guest specific attributes and they also used by model to predict guests online check-in behavior. For detailed information of the dataset, please refer to Data Dictionary.
## 2.2. Methodology
Applications in which the training data comprises examples of the input vectors along with their corresponding target vectors are known as supervised learning problems. Cases such as the digit recognition example, in which the aim is to assign each input vector to one of a finite number of discrete categories, are called classification problems (Mitchell, 1997).
Since our dataset includes information that whether guests do online check-in, online check-in proximity prediction can be turned into a two-class supervised learning problem. Using classification algorithms, I predicted which class the guest more close to and evaluated the performance values of the obtained results according to the benchmarking criteria in the literature and assessed whether they were within acceptable limits.
	Hotel Guest Online Check-in Likelihood
The main objective of this study is to show that online check-in likelihood of hotel guests is a learnable problem by machine learning methodologies. In the terminology of statistics if define the problem: guests have two categories as OnlineCheckin:YES and OnlineCheckin:NO. In this case, each input vector may belong to one of two categories. The probability that a new sample belongs to a category will be that class distance, and the sum of these probabilities must equal 1.
p(OnlineCheckin:YES)= 1-p(OnlineCheckin:NO)

Every observed response is in set of binary labeled examples:
y_i∈{OnlineCheckin:NO,OnlineCheckin:YES}≡y_i∈{0,1}

The main objective function to minimize is:
∑_(i=1)^N〖y_i  log⁡(y_i ) ̂ +(1-y_i )  log⁡(1-(y_i ) ̂ ) 〗
