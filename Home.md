Project Narrative: Customer Churn Prediction using Artificial Neural Networks

In today's highly competitive business environment, customer churn is a critical issue for companies across industries. Identifying customers who are likely to churn and implementing proactive retention strategies can significantly impact business performance. In this project, I developed a customer churn prediction model using Artificial Neural Networks (ANN) to help a fictional bank reduce customer attrition.

Data Preparation and Preprocessing:
The dataset used for this project is the Churn Modelling dataset, which contains information about bank customers, including their demographics, account details, and churn status.
I preprocessed the data by encoding categorical variables using LabelEncoder and OneHotEncoder, and standardized numerical variables using StandardScaler.
Model Development:
I used TensorFlow and Keras to build the ANN model, consisting of an input layer, two hidden layers with ReLU activation functions, and an output layer with a sigmoid activation function.
The model was compiled using the Adam optimizer and binary cross entropy loss function, and trained on the preprocessed dataset for 100 epochs.
Model Evaluation and Prediction:
The trained model achieved a satisfactory accuracy on the test set, indicating its ability to predict customer churn.
I used the model to predict the churn probability for a new customer, demonstrating its practical application in identifying at-risk customers.
Business Impact:
By leveraging this model, businesses can proactively identify customers at risk of churn and implement targeted retention strategies to improve customer retention and ultimately, business profitability.
