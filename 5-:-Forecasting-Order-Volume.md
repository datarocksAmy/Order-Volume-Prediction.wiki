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
  prophet_model = Prophet(seasonality_mode='multiplicative', daily_seasonality=True))
  ```
  With multiplicative comes compounding effect with percentage growth. This sort of data tends to show an exponential trend. <br>
For businesses, specifically in sales, everyone would definitely want to have that "exponential growth" - making more money 💰!

<br>

### Evaluate
Overall forecast graph : <br>
[[https://github.com/datarocksAmy/Order-Volume-Prediction/blob/main/graphs/forecast%20volume%202%20days%20out.png|width=800px]]

There are a couple of data that come with negative order volume ( points below 0 line in the above graph ) -  a wild guess is customer return orders or recall of product... etc. This explains the graph below with negative percentages and negative predicted order volumes in the output later on.  <br>

Based on the `trend` ( see below graph - first row ), we can validate that the sales volume within this 50 days in 2016 is definitely booming! <br>

[[https://github.com/datarocksAmy/Order-Volume-Prediction/blob/main/graphs/prophet%20components.png|width=800px]]

<br> 

On `weekly` level, Wednesday is our best day to make the most sales! Not so much on Fridays and weekends. <br>
On `daily` landscape, customers seem to start putting in orders around 8:30 a.m. and peak around **lunch time ( first peak : 12 p.m. )** and **dinner time ( second peak : 6 p.m. )**.
Based on these info, we can develop sales strategy ( e.g. promotions ... ) around specific time frame. <br>
If we have more details relevant to order volumes ( customer demographic, occupations, industry ...), we can further breakdown, analyze and generate client profiles.

<br> 

### Output 
Forecast granularity would be on the hourly level per day. <br>
Below is a raw sample output for forecast out 2 days : <br>
[[https://github.com/datarocksAmy/Order-Volume-Prediction/blob/main/graphs/Q5%20forecast%20output.png|width=200px]]


