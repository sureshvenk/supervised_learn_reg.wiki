The price of used cars depends on many factors. As there are uncertainties in the price of the used car, leveraging a model to predict the price of the used cars is imperative to help the business understand how exactly the prices vary with the independent variables. Businesses can accordingly devise profitable strategies to meet certain price levels.

In this notebook, I am using a linear regression model to predict the price of the users' cars; which is simple and suitable for the data set. The dataset contains various independent variables such as year, model, engines, etc. that are being analyzed. The data was trained by the model and cross-validated for accuracy of trained and test set using Mean Absolute Error

## Problem:
The dataset aims to answer the following key questions:

* Does various independent variables really affect the Price?
* What are the independent variables actually affecting the Price?
* Does increase in the power of cars increase the value of cars?
* Does engine and fuel type have any correlation to the prices?
* Does any specific fuel type increase the price of cars?
* Does mileage affect the price for any specific fuel type?
* What is the price dispersion with year model and transmission and fuel type?

## The analysis covered in this notebook are as follows:

* Load, explore and visualize the data
* Data pre-processing
* Data exploratory analysis - univariate and bivariate analysis
* Data preparation - outlier treatment
* Build linear regression model to predict the price of used cars and check the MAE
* Model performance evaluation
* Insights and recommendations

## Data Dictionary:
* S.No. : Serial Number
* Name : Name of the car which includes Brand name and Model name
* Location : The location in which the car is being sold or is available for purchase Cities
* Year : Manufacturing year of the car
* Kilometers_driven : The total kilometers driven in the car by the previous owner(s) in KM.
* Fuel_Type : The type of fuel used by the car. (Petrol, Diesel, Electric, CNG, LPG)
* Transmission : The type of transmission used by the car. (Automatic / Manual)
* Owner : Type of ownership
* Mileage : The standard mileage offered by the car company in kmpl or km/kg
* Engine : The displacement volume of the engine in CC.
* Power : The maximum power of the engine in bhp.
* Seats : The number of seats in the car.
* New_Price : The price of a new car of the same model in INR Lakhs.(1 Lakh = 100, 000)
* Price : The price of the used car in INR Lakhs (1 Lakh = 100, 000)