
<p align="center">
  <img width="800" height="300" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/4fec153d-7280-446c-8e81-b0977485beed"
       </p>
	

## B3_predict_shares by, Bruno Geraldine

	**Project Overview:
	This project covers the end-to-end process of financial time series data ingestion, processing, exploratory analysis, visualization,
	and predictive modeling.
	It explores different Machine Learning approaches for financial time series forecasting, including an LSTM neural network implemented
	with TensorFlow/Keras and a Prophet-based forecasting model used in the Streamlit application.
	The project also includes a regression analysis using Scikit-Learn's MLPRegressor to compare predicted and actual values.
	This project envisages PETR4 assets belonging to the Petrobras company only for use in the application of the TensorFlow-Keras machine learning algorithm, 
	which can be replicated to any other asset for the purpose of developing linear regression skills in time series and therefore does not have
	the Instructional nature for advice on buying and/or selling assets on the stock exchange. If you decide to follow this project as a guide for financial transactions, 
	know that you will do it of your own free will and the risks will be yours alone and exclusive.**
 

## LSTM Model – TensorFlow/Keras

This section presents the results of the LSTM neural network developed using TensorFlow/Keras as part of the project's time series forecasting experiments.

The following visualizations illustrate the model validation process and its forecasting results.
	
## Model Validation:

<p align="center">
	<img width="1000" height="400" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/cb79cc44-997b-4434-9170-59c07e0e4a1a"
</p>


	
## Historycal Data + Prediction

<p align="center">
	<img width="1000" height="400" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/b3e8edd3-231d-418b-b4ef-125a4471a91c"
</p>

	
<p align="center">
	<img width="1000" height="400" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/e9cb0e22-c212-4201-8eb0-65eebd4d1f9d"
</p>

### Forecast prices table from model LSTM:

<p align="center">
	<img width="200" height="500" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/8c170e83-9945-411c-aca2-521e8ce68448"
</p>

	
## Predicted vs. Actual Values – MLPRegressor (Scikit-Learn)

This section presents a comparison between predicted and actual values using Scikit-Learn's MLPRegressor, providing an additional regression-based evaluation of the forecasting results.
	
<p align="center">
	<img width="1000" height="300" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/cbfcd99c-ed65-45c4-9444-ddfb720f44fe"
</p>

___________________________________________________________________________________________________________________________________________________

## Streamlit Application – Prophet Forecasting Model

Although the project includes an LSTM implementation using TensorFlow/Keras, the current Streamlit application uses Facebook Prophet for time series forecasting.

The application retrieves historical stock market data through Yahoo Finance (`yfinance`) and uses the closing price (`Close`) as the target variable.

The forecasting workflow consists of:

1. Retrieving historical stock market data.
2. Preparing the dataset by selecting the date and closing price.
3. Renaming the columns to `ds` and `y`, as required by Prophet.
4. Training the Prophet forecasting model.
5. Generating future business-day predictions based on the selected forecasting horizon.
6. Displaying predicted values, confidence intervals, and forecast components through interactive visualizations.

The application allows users to select a stock and define a forecasting horizon ranging from 10 to 90 business days.

**Important distinction:** The LSTM model documented in this repository and the Prophet model used by the current Streamlit application are separate implementations. The application should therefore not be described as an LSTM-based deployment.

## Defining and guiding buying and/or selling with Bollinger Band and MACD
	
### Bollinger Bands
	
Bollinger bands Bollinger bands concepts When the price of an asset breaks through the upper band, we observe an upward trend for the asset. On the other hand, if the price stays below the lower band, then there is a bearish trend. Bollinger bands work well for trending markets. This shows that, if used to analyze assets that deviate from this premise, they may not be as useful. Strategies using bollinger bands Some strategies based on this analysis tool are used. They are: 
	* Crossing of prices with the bands
	* Price above or below the bands 
	* Criterion for exiting the operation (Stop)
	
Graphical visualization of bollinger bands

<p align="center">
	<img width="1000" height="300" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/c4db970f-54e1-469e-af88-3e64b20ff125"
</p>

### MACD Indicator
One of the most popular technical analysis indicators, the MACD, is widely used by traders in a variety of markets. This indicator, as we see in this technical analysis, can give strong signals of acceleration or reversal of trends in the prices of an asset. While not foolproof (no indicator is), the MACD provides very valuable insights for the trader who knows how to use it.
	The MACD Indicator is a way of predicting market movements. Therefore, its use is more common (and effective) to identify the beginning or end of a trend. 113 This happens most often when the MACD line crosses the signal line.
	If the crossing occurs in a bullish signal, the tendency is for this asset to appreciate soon. The opposite is true: if the MACD crosses the signal line downwards, the asset tends to move downwards. 
	
Graphical visualization of MACD orientation

<p align="center">
	<img width="1000" height="300" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/328e3295-4ec9-4c25-b6f5-088c5e2010f1"
</p>


	
 ps.: This project is not intended to guide, advise or indicate financial market actions for buying and/or selling, nor is it intended to analyze companies' commercial situations.
The main objective of this work is to present my technical skills in data processing and analysis as well as in the implementation of machine-learn algorithms.
 
 
 

years 2012 to 2023

**Live Streamlit Application – Prophet-based Forecasting**

[Open the Streamlit Application](https://brunogeraldine-b3-prediction-share-bmg-2023-app-xnqaix.streamlit.app/)

[B3 times series - Data](https://www.b3.com.br/pt_br/market-data-e-indices/servicos-de-dados/market-data/historico/mercado-a-vista/series-historicas/)

[File Layout - Quotations History](https://www.b3.com.br/data/files/33/67/B9/50/D84057102C784E47AC094EA8/SeriesHistoricas_Layout.pdf)

				       
Applied technologies:


<p align="left">
	<img width="90" height="40" src="https://github.com/BrunoGeraldine/B3_Prediction_2023/assets/87772120/2a73bee3-7f7b-45df-aa6e-09458c5cde84"
</p>  

	
<p align="center">
	<img width="90" height="40" src="https://user-images.githubusercontent.com/87772120/159763266-78c6c238-ce8f-409e-a68e-4a40d93fd612.png"
	     </p>

	
<p align="right">
	<img width="90" height="40" src="https://user-images.githubusercontent.com/87772120/159763028-04a8034b-4cb4-49dd-9a1f-da66539fee47.png"
	     </p>

	
<p align="left">
	<img width="90" height="40" src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/512d5c23-2998-4d14-844b-2f7cdb59e39b"
</p> 	
	
	
<p align="center">
	<img width="90" height="40"  src="https://github.com/BrunoGeraldine/B3_Prediction_share_bmg_2023/assets/87772120/62aa31b9-4176-4bca-a8d0-ba8630d16b49"
	     </p>
	
	
<p align="right">
	<img width="90" height="40"  src="https://user-images.githubusercontent.com/87772120/159761744-dd023ad0-5573-43d6-8411-bccbee11a396.png"
	     </p>


<p align="left">
	<img width="90" height="40"  src="https://user-images.githubusercontent.com/87772120/159762122-2c53b719-9bd1-4d48-9501-b5b63ae3e214.png"
	     </p>

	
<p align="center">
	<img width="90" height="40" src="https://user-images.githubusercontent.com/87772120/159751017-a48e40fb-ccd6-49ad-8f12-5b5812c38066.png"]
	     </p> 

	
<p align="right">
	<img width="90" height="40" src="https://user-images.githubusercontent.com/87772120/159762382-0c6b6b0d-ce87-436e-a176-244a1b4eb3b6.png"
	     </p>

	
<p align="left">
	<img width="90" height="40" src="https://user-images.githubusercontent.com/87772120/159757447-f8e814e7-c076-4980-833e-2f9c1bd61863.png"
	     </p>

#The End!
