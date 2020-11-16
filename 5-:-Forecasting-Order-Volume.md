## 🧠 Question
Write a function in Python that takes in a dataset (.csv file; see data/hourly_volume.csv for sample data) and a number of days forward, and generates predictions for hourly order volume. Feel free to use any existing libraries/packages. <br>


🥫 _Note:_ <br>
1) Forecasts should be produced starting at the end of the supplied dataset. <br>
E.g. if the dataset contains data up to 2018-01-31 and days_forward is 2, then your function should return predictions for every date in [2018-02-01 00:00:00, 2018-02-02 23:00:00].
2) Your function should return a data table with only two columns: the first one referring to order hour (formatted like example dates in this comment) and the second one referring to the predicted order volume.

<br>

## Thoughts 🧐
Thanks to Facebook's Core Data Science team releasing this amazing open source - [Prophet](https://facebook.github.io/prophet/)! <br>
I have applied this package to forecast the order volume since it's related to time series data.


### Overview + Data
`hourly_volume.csv` - data provided only has a time range of **50 days** within the same year. Thus, we excluded potential observation of yearly seasonality due to limited data points. <br> 
No special US holidays are included within the timeframe as well. <br>
Default Prophet `seasonality_mode` - seasonality effect - is `additive`. This type of mode fits better with data that shows a liner trend in the long run. Since we're dealing with "sales orders / volumes", `multiplicative` would be more suitable in this scenario. See next section "Param" for more detail explanation.
<br>


### Param
  ```python
  # Initiate Prophet w/ multiplicative mode
  prophet_model = Prophet(seasonality_mode='multiplicative')
  ```
  With multiplicative comes compounding effect with percentage growth. This sort of data tends to show an exponential trend. For businesses, specifically in sales, everyone would definitely want to have that "exponential growth" - more money!

<br>

### Evaluate

[[https://github.com/datarocksAmy/Order-Volume-Prediction/blob/main/graphs/Q5%20forecast%20output.png|width=200px]]


### Summary