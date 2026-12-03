# Abalone

Abalone age is found by cutting the shell and counting growth rings under a microscope. This is a slow and destructive process. This project predicts abalone age from physical measurements. It uses the UCI Abalone dataset and the PyCaret 4.0 RegressionExperiment workflow provided through GitHub. Rings was removed to prevent target leakage. Three regression models were compared on a 70/30 train/test split (2,923 training and 1,254 test rows): linear regression, ridge regression and random forest. Random forest performed best, with cross-validated RMSE 2.193, MAE 1.552 and R² 0.539, compared with RMSE 2.241 and R² 0.518 for ridge regression and RMSE 2.274 and R² 0.500 for linear regression. The linear models explained about 50–52% of the variance, so the non-linear model did better. Overall, abalone age is hard to predict from physical measurements alone, which matches the dataset documentation's note that location and food availability may also be needed.


Youtube link https://youtu.be/4Rl1vW0tIZk
