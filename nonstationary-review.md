## An Experimental Review of Nonstationary Time Series Transformation Methods

Data preprocessing is a key step for mining and learning from data, and one of its main activities is the transformation of data. This activity is very important in the context of time series prediction since most time series models assume the property of stationarity, i.e., statistical properties do not change over time, which in practice is the exception and not the rule in most real datasets.

Starting from version 4.0, the TSPred R-Package provides functions for addressing nonstationarity in time series. These functions implement several transformation methods which are known for aiding the prediction of nonstationary time series. Using ARMA as a baseline prediction model, TSPred enables the comparative analysis of the effects of each implemented nonstationary time series transformation method to the problem of time series prediction. In order to perform such comparison, useful benchmark datasets from time series prediction competitions and other real macroeconomic datasets were also made available in the package.

Henceforth, a tutorial for conducting such comparative analysis is presented. Suitable nonstationary time series transformation methods provided improvements of more than 30% in prediction accuracy for half of the evaluated time series, and improved the prediction in more than 95% for 10% of the time series. 

### Datasets



we have included some benchmark prediction competition datasets. Some of the cited evaluation processes with respect to 5 of the most important time series prediction competitions organized so far are presented in the following.
* __[The CATS Competition Experiment](CATS)__
* __[The NN3 / NN5 Competition Experiment](NN3-NN5)__
