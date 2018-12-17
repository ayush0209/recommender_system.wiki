# **recommender_system**

## **recommender.py**

This file contains the main function. It reads excel file containing the user-ratings data and then split it into training and testing data-set. These data-sets are passed onto function contained in file _feeder.py_ for further processing.

## **feeder.py**

In the function named _feed_training_and_testing_data_set_, four tasks are performed-
* Declaration of three arrays and three variables in shared memory.Shared memory is used to store results from processing done by four simultaneously running process.
* Function _average_out_ratings_and_row_normalize_ is called for averaging out and normalizing ratings for each user i.e. user's average rating is subtracted from all ratings of that user and then ratings are normalized by dividing each rating of that user with the magnitude of user's rating-vector.
* Several process are created and started to run on module named _rating_calculator_ in file _rater.py_.
* Modules in file _evaluator.py_ named _RMSE_, _average_precision_at_topK_ and _spearman_rank_correlation_calculator_ are called to evaluate the results obtained from the model.

## **rater.py**

Each and every process out of _npr_ number of process perform this set of tasks-
* Calculate similarity score matrix which is a symmetric matrix containing the similarity score of each user with every other user.
* Find list of users similar to user for which we need to make recommendation and then sort this list based on their similarity score.
* To predict the rating of an item for that user, find the weighted average of actual ratings of at-most top 10 similar users, with weights being their similarity score.
*  Lock is acquired by every process before writing user id, actual rating and predicted rating in arrays in the shared memory.
* After all the assigned number of predictions are made by a process, RMSE is calculated for that number of predictions and written in excel file named _answer.xlsx_

## **evaluator.py**

* RMSE for complete testing data-set is calculated from RMSEs calculated by all the process, contained in _answer.xlsx_ file. 
* One thousand users are selected randomly and precision at top 10 is calculated for all of them. Average precision at top 10 is simply just the mean of all 1000 precision at top 10 calculated previously. 
* Spearman Rank Correlation is calculated by first ranking the actual ratings and the predicted ratings lists and then finding correlation coefficient.


