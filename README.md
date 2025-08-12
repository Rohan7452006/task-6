# task-6
I've implemented a K-Nearest Neighbors (KNN) classification model on the Iris.csv dataset. KNN is a simple, non-parametric algorithm used for both classification and regression. The core idea is to classify a new data point based on the majority class of its 'k' nearest neighbors in the feature space.

📈 Experimenting with 'K' and Model Evaluation

The choice of 'k' is a critical parameter in KNN. A small 'k' can make the model sensitive to noise, while a large 'k' can blur the decision boundaries between classes. To find the optimal 'k', I trained the model with different 'k' values from 1 to 20 and evaluated their accuracy.

The plot shows that the model achieves the highest accuracy with K=3. Using this optimal value, the final model achieved an accuracy of 1.0000 on the test set.

To further evaluate the model, I generated a confusion matrix:

The confusion matrix shows that the model made no incorrect predictions on the test set. All Iris-setosa, Iris-versicolor, and Iris-virginica flowers were classified correctly.

🖼️ Visualizing Decision Boundaries

To understand how the KNN model makes its classifications, I visualized its decision boundaries. Since the dataset has four features, I used Principal Component Analysis (PCA) to reduce the dimensionality to two principal components, allowing for a 2D plot.

The plot below shows the data points from the test set, colored by their actual species. The shaded regions represent the decision boundaries of the KNN model trained on the reduced data. Each shaded region corresponds to the class that the model would predict for any new data point falling within that area.
