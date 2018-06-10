## An Experimental Review of Nonstationary Time Series Transformation Methods

Most time series models assume the series is stationary, i.e., their statistical properties do not change over time. However, the presence of stationarity is the exception and not the rule in most real-world datasets. If overlooked, nonstationarity properties may cause misleading statistical inferences and bad or unexpected prediction results. Regarding this issue, starting from version 4.0, the TSPred R-Package provides functions for addressing nonstationarity in time series. These functions implement some of the most researched transformation methods which are known for aiding the prediction of nonstationary time series. Using ARMA as a baseline prediction model, TSPred enables the comparative analysis of the effects of each implemented nonstationary time series transformation method to the problem of time series prediction. In order to perform such comparison, useful benchmark datasets from time series prediction competitions and other real macroeconomic datasets were also made available in the package.

Henceforth, a tutorial for conducting such comparative analysis is presented. Results show that suitable nonstationary time series transformation methods provided improvements of more than 30% in prediction accuracy for half of the evaluated time series, and improved the prediction in more than 95% for 10% of the time series.

### Datasets
---
The datasets adopted for comparing the implemented nonstationary time series transformation methods are originated from the time series prediction competitions CATS, NN3 and NN5, and real macroeconomic observations collected
by the Institute of Applied Economic Research of Brazil (Ipea). A detailed description of the datasets is presented in the following pages:
* __[CATS Competition](CATS)__
* __[NN3 / NN5 Competition](NN3-NN5)__
* __[Ipea Dataset](Ipea)__

The statistical properties of the presented datasets may be obtained by the following code:

`#Install hydroGOF package, used for calculating MSE errors`
`> install.packages("hydroGOF")`

`#Load DMwR package`
`> library("hydroGOF")`

`#Load the datasets CATS and CATS.cont`
`> data(CATS,CATS.cont)`


--- 
#### References
A. Lendasse, E. Oja, O. Simula, M. Verleysen, and others, 2004, Time Series Prediction Competition: The CATS Benchmark, In: IJCNN’2004–International Joint Conference on Neural Networks

A. Lendasse, E. Oja, O. Simula, and M. Verleysen, 2007, Time series prediction competition: The CATS benchmark, Neurocomputing, v. 70, n. 13–15 (Aug.), p. 2325–2329.

---
[Back to TSPred R-Package](Home)