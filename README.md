#Hybrid Stock Recommendation System using LSTM and FinBERT
Overview

This project presents a hybrid stock recommendation system that combines LSTM-based time series forecasting with FinBERT sentiment analysis to generate Buy, Sell, or Hold signals. It integrates historical stock data with real-time financial news to improve prediction quality.

Features
LSTM model for stock price prediction
FinBERT-based financial sentiment analysis
Integration of quantitative and qualitative data
Recommendation engine producing Buy/Sell/Hold signals
Methodology
Collected historical stock data (Open, High, Low, Close, Volume)
Applied preprocessing and normalization using MinMaxScaler
Trained LSTM model on time-series data
Extracted sentiment from financial news using FinBERT
Combined model outputs to generate final recommendations
Tech Stack
Python
LSTM (Deep Learning)
FinBERT (NLP)
Pandas, NumPy, Scikit-learn
Research Paper



Future Work
Incorporate real-time trading signals
Improve feature engineering
Explore ensemble models
