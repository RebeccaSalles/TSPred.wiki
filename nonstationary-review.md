## An Experimental Review of Nonstationary Time Series Transformation Methods

Most time series models assume the series is stationary, i.e., their statistical properties do not change over time. However, the presence of stationarity is the exception and not the rule in most real-world datasets. If overlooked, nonstationarity properties may cause misleading statistical inferences and bad or unexpected prediction results. 

Regarding this issue, starting from version 4.0, the TSPred R-Package provides functions for addressing nonstationarity in time series. These functions implement some of the most researched transformation methods which are known for aiding the prediction of nonstationary time series. Using ARMA as a baseline prediction model, TSPred enables the comparative analysis of the effects of each implemented nonstationary time series transformation method to the problem of time series prediction. In order to perform such comparison, useful benchmark datasets from time series prediction competitions and other real macroeconomic datasets were also made available in the package.

Henceforth, a tutorial for conducting such comparative analysis is presented. Results show that suitable nonstationary time series transformation methods provided improvements of more than 30% in prediction accuracy for half of the evaluated time series, and improved the prediction in more than 95% for 10% of the time series.

---
### Datasets

The datasets adopted for comparing the implemented nonstationary time series transformation methods are originated from the time series prediction competitions CATS, NN3 and NN5, and real macroeconomic observations collected
by the Institute of Applied Economic Research of Brazil (Ipea). 

These datasets present a reasonable number of time series with different types of nonstationarity and statistical properties. These different properties help provide a good discussion on the effects of the implemented transformation methods to time series prediction.

A detailed description of the datasets is presented in the following pages:
* __[CATS Competition](CATS)__
* __[NN3 / NN5 Competition](NN3-NN5)__
* __[Ipea Dataset](Ipea)__

The presented datasets may be obtained by the following code:
###### Loading the datasets:
~~~~~~
#Load TSPred package
> library("TSPred")

#Load the datasets CATS, NN3, NN5, Ipea_D, and Ipea_M 
> data(CATS,NN3.A,NN5.A,ipeadata_d,ipeadata_m)
~~~~~~

--- 
#### Comparing nonstationary time series transformation methods

TSPred R-Package provides functions for addressing nonstationarity in time series via the following transformation methods: natural logarithmic transform (__LT__), common (i.e., base 10) logarithmic transform (__LT10__), Box-Cox transform (__BCT__), percentage change transform (__PCT__), moving average smoother (__MAS__), detrending (__DT__), simple differencing (__DIF__), seasonal differencing (__SDIF__), both simple and seasonal differencing (__DIFs__), (maximal overlap discrete) wavelet transform (__WT__), and empirical mode decomposition transform (__EMD__).

Using ARMA as a baseline prediction model, TSPred enables the comparative analysis of the effects of each implemented nonstationary time series transformation method to the problem of time series prediction. To perform such analysis we may implement and make use of a function like __fittestArimaTrans __ for automatically transforming a time series, performing ARIMA prediction and reverse transforming the predicted values.

##### Transforming a time series, performing ARIMA prediction and reverse transforming predictions
~~~~~~
> fittestArimaTrans <- function(timeseries, timeseries.test, max.d=2, max.D=1, stationary=FALSE, trans=NULL, transPar=NULL, revTrans=NULL, revTransPar=NULL){
    require("forecast")
    
    #transforms the time series if a transformation function is given
    transform <- function(timeseries,trans,transPar){
      if(!is.null(trans)) timeseries <- do.call(trans, c(list(timeseries),transPar))
      return(timeseries)
    }
    t_ts <- transform(timeseries,trans,transPar)
    
    #Best fit ARIMA
    fitARIMA <- forecast::auto.arima(timeseries, max.d=max.d, max.D=max.D, stationary=stationary)

    #Fitness criteria: computing quality measures
    fitness.criteria <- data.frame(AICc=fitARIMA$aicc,AIC=fitARIMA$aic,BIC=fitARIMA$bic,logLik=fitARIMA$loglik)
    
    #computing predictions
    prediction <- forecast::forecast(fitARIMA, h=n.ahead)
    
    #reverse transforming the predictions
    if(!is.null(trans) & !is.null(revTrans)){
      prediction$mean <- do.call(revTrans, c(list(prediction$mean),revTransPar))
    }
    pred.mean <- ts(prediction$mean,start=i.n.ahead)
    
    #computing prediction error measures
    MSE <- TSPred::MSE(timeseries.test, pred.mean)
    NMSE <- TSPred::NMSE(timeseries.test, pred.mean, timeseries)
    MAPE <- TSPred::MAPE(timeseries.test, pred.mean)
    sMAPE <- TSPred::sMAPE(timeseries.test, pred.mean)
    MaxError <- TSPred::MAXError(timeseries.test, pred.mean)
    
    #Prediction criteria: prediction error measures
    pred.criteria <- data.frame(MSE=MSE,NMSE=NMSE,MAPE=MAPE,sMAPE=sMAPE,MaxError=MaxError)

    #append results in a list
    return(list(model=fitARIMA, fit.measures=fitness.criteria, pred=pred.mean, errors=pred.criteria))
}
~~~~~~

--- 
#### Results and experiment reproducibility

All datasets, implemented functions and results/plots of the described comparative analysis are available in the following RData files.



Also, the experiment can be reproduced by using the following calls: 
~~~~~~
~~~~~~

---
[Back to TSPred R-Package](Home)