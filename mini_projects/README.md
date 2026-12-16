# Mini Projects

This folder contains two end-to-end machine-learning notebooks, from data preparation and exploratory analysis through modelling and evaluation.

## Smart Cart — Customer Segmentation

[Open the notebook](notebooks/smart_cart.ipynb)

Smart Cart groups retail customers into meaningful segments so that marketing and customer-engagement efforts can be better targeted. The notebook cleans customer and purchase data, fills missing income values, engineers features such as age, customer tenure, total children, and total spending, and consolidates education and marital-status categories. It removes implausible records, one-hot encodes categorical features, and standardizes the dataset before reducing it to three principal components with PCA.

The project compares cluster quality with the elbow method and silhouette scores, then builds four customer groups using K-Means and agglomerative clustering. Interactive-style visualizations—including 3D cluster projections, cluster counts, spending-versus-income plots, and a cluster summary—help characterize the resulting customer profiles.

## Credit Wise — Loan Approval Prediction

[Open the notebook](notebooks/credit_wise.ipynb)

Credit Wise explores a loan-approval dataset and predicts whether a loan application will be approved. It begins by imputing missing numeric and categorical values, then uses visual analysis to examine approval rates, applicant demographics, income distributions, and the relationship between financial measures—such as income, debt-to-income ratio, savings, and credit score—and approval outcomes.

For modelling, the notebook label-encodes the target and education level, prepares additional categorical features with one-hot encoding, examines correlations, splits the data into training and test sets, and scales the features. It trains and compares Logistic Regression, Gaussian Naive Bayes, and K-Nearest Neighbors models using accuracy, precision, recall, F1 score, and a confusion matrix to assess loan-approval predictions.