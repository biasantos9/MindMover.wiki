Since real-time acquisition and classification of EEG signals are expected, it was necessary to determine a trigger for the classifying a 2,5 second signal segment. To achieve that, event related potentials analysis was conducted.

After pre-processing and extraction of the selected features, it becomes necessary to classify them accordingly to different models before stepping to the neurofeedback stage. In this step, a multiclass classification problem ("up", "down", "left" and "right") was addressed.

The mentioned dataset is balanced, as indicated in table 1. 20% was reseved as the test set, while the remaining 80% was used as training set. The models were evaluated through cross-validation with 5 folds, employing a validation set comprising 20% of the training set.

![sub](https://github.com/user-attachments/assets/e2277089-1def-42fe-b664-a2dfad74405a)
![belanced2](https://github.com/user-attachments/assets/4147d8dc-3a69-448d-84c6-452f33a62d96)

## Classification methods
Different classification methods were analiyzed to determined the model that best fits the given dataset. GridSearch function was used to search for the best hyperparameters for a given training set.

### Support Vector Machine
Support Vector Machine is a supervised method that tries to compute a hyperplane that better separates the classes, by maximizing the distance between each class in an N-dimensional space. We can have both linear and nonlinear SVM, depending on the type of data that we are facing. SVM has been used widely for classification of EEG signals for the diagnosis of neurological disorders such as epilepsy and sleep disorders.[2] SVM shows good generalization performance for high dimensional data due to its convex optimization problem [3].

In this case, some estimated parameters were the values of 'C', 'kernel' and 'degree'.

### Linear Discriminant Analysis
LDA is a supervised method used for multi-class classification problems. It separates classes with multiple features through data dimensionality reduction. It is driven by the following criteria: maximizing the distance between the means of two classes and by minimizing the variance within individual classes [4]. The purpose of the LDA classification is to assign observations to the corresponding class based on a set of measurements or predictors by finding an optimal linear transformation that maximizes the class separability. Technically, LDA achieves optimal solutions when predictors or the feature vector is multivariate normally distributed in each group class and when the different group classes have similar covariance [5]. It was reported to be used as a classifier for human emotions from EEG signals.[6]

The varying parameters were 'solver' and 'shrinkage'.

### K-Nearest Neighbour
Non-parametric method, supervised learning classifier, which uses the proximity to make classifications or predictions about the grouping of an individual data point [7]. Classifies a data point according to most of the neighbours. KNN algorithm completes it execution in two steps, first finding the number of nearest neighbors and second classifying the data point into class using first step. To find the neighbour, it makes use of metrics like Euclidean distance [8]. In EEG application, multiple researchers carried out classification tasks using KNN for several applications such as BCI, physiological and clinical applications [9].

Regarding KNN, the ideal parameters calculated were 'n_neighbours', 'weights' and 'algorithm'.

## Results
After analyzing the classification report provided by each one of the mentioned models and by comparing them (as seen in table 2), SVM was selected as best model to be performed and the ratio between alpha over beta will be the feature extracted using the Welch's method (accuracy=0.42). The model had as best parameters: 'C'= 10, 'degree'= 1 and 'kernel'='rbf'.

![ind1](https://github.com/user-attachments/assets/eaf1306c-4420-4f49-a547-8f154b956363)

In table 3, it's presented the final classification report (with recall, accuracy and f1-score) for each class for the selected model and feature.

![class1](https://github.com/user-attachments/assets/73c2f43c-3c51-44a3-aec3-228759b76967)

However, the metrics obtained for each model weren't satisfactory due to the high influence of noise and signal artifacts.

References
[1] https://www.nature.com/articles/s41597-022-01147-2/tables/5
[2] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10385593/
[3] https://www.sciencedirect.com/science/article/abs/pii/S0957417418302100
[4] https://www.ibm.com/topics/linear-discriminant-analysis
[5] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5127828/
[6] https://ieeexplore.ieee.org/document/7095376
[7] https://www.ibm.com/topics/knn
[8] https://www.sciencedirect.com/science/article/pii/S1877050918320891?ref=pdf_download&fr=RR-2&rr=87b7cbdaca365bec
[9] https://link.springer.com/chapter/10.1007/978-981-15-2317-5_47
