Welcome to the Time-Series-Analysis---US-traffic-Data wiki!


### Problem Statement:
Time Series analysis on U.S Air Carrier Traffic data recording from January 2000 to February 2020. To find some underlying principles or patterns which might help us in understanding the data in a better way and in addition, will help us in forecasting.

Data Collection:
Link: https://www.transtats.bts.gov/TRAFFIC
 
### Pre-Processing:	
 
We change the datatype of Period Column from string to pandas’ Datetime.
We set timestamps as indexes for the data frame.

### Exploratory data analysis:
1.	Line Chart of Data:
2.	Moving Average Chart:
 
Inferences Obtain from Chart:
1.	Data is seasonal(12 months).
2.	Data is showing an upward/increasing trend.
3.	Every year peak is reached in May and the lowest point is observed in Feb. (for most years)
4.	In Sep-2001, the Total drops to its ever lowest and then rises again.
5.	Small decrease is observed in Feb-2009. 
6.	After Feb-2009 a constant yearly/seasonal increases are observed.

 
To see the trend, we plot line charts and 
Seasonal Decompose with Multiplicative Model 
Seasonal Decompose with Additive Model
 
### Selecting Vales of p, d, q for ARIMA/sARIMA:
 
The value of p can be interpreted from the Partial Autocorrelation graph. From the graph we can infer that value of p=2 as till 2 we can see an exponential decrease and then the values waves around the 0.0 mark.

The value of q can be interpreted from the Autocorrelation graph. From the above graph we can infer that the value of q =10 as till 10, the values are decreasing gradually and then waves around the 0.0 mark. 

The value of d is taken as 1. This is due to the fact that we only took one difference/lag. A seasonal lag of 12 months was used in order to make the data stationary.

## Models:
1.	Exponential Smoothing (SE): 
Exponential smoothing forecasting methods are similar in that a prediction is a weighted sum of past observations, but the model explicitly uses an exponentially decreasing weight for past observations.
 
2.	Simple Exponential Smoothing (SES):
Simple Exponential Smoothing is a time series forecasting method for univariate data without a trend or seasonality. It requires a single parameter, called alpha (a), also called the smoothing factor or smoothing coefficient. Here, this model is of no use as we have to predict seasonality. Although we are presenting the chart that we get after forecasting using this technique.
 
3.	ARIMA Model:
ARIMA, short for 'Auto-Regressive Integrated Moving Average' is actually a class of models that 'explains' a given time series based on its own past values, that is, its own lags and the lagged forecast errors, so that equation can be used to forecast future values
 

4.	SARIMA Model:
Seasonal Autoregressive Integrated Moving Average, SARIMA or Seasonal ARIMA, is an extension of ARIMA that explicitly supports univariate time series data with a seasonal component. It adds three new hyperparameters to specify the autoregression (AR), differencing (I), and moving average (MA) for the seasonal component of the series, as well as an additional parameter for the period of the seasonality.
 
Results:
After training the models and testing on the last 12 months, the following are the values of Mean Absolute Error for each model.
Models:	MAE (mean absolute error)	AIC
sARIMA	2614008.973	7057.76
ARIMA	10491974.38	7653.584
Simple Exponential Smoothing	15861373.74	7232.925
Exponential Smoothing	2187282.306	6706.494

From the above values, the least error can be observed in Exponential Smoothing so we will be forecasting for the next 12 months on the basis of this model.
Results of the forecast are:
 
	            Predicted-Total
Period	
03-2020	9.440482e+07
04-2020	9.100936e+07
05-2020	9.680822e+07
06-2020	1.028702e+08
07-2020	1.078038e+08
08-2020	1.038640e+08
09-2020	8.777691e+07
10-2020	9.233961e+07
11-2020	8.540062e+07
12-2020	9.140979e+07
01-2021	8.394398e+07
02-2021	7.748622e+07

