```r
library(TSPred)

if(tensorflow::tf_version() < "2.0") tensorflow::install_tensorflow(version="2.0.0")
```

```r
#Defining the dataset
data(CATS,CATS.cont)
data <- rbind(CATS[5],CATS.cont[5])
test_len <- nrow(CATS.cont[5])
```

```r
# Defining data processing objects
data_subsetting <- subsetting(test_len=test_len)

mapping_based <- list(BCT=BoxCoxT(lambda=NULL))
splitting_based <- list(EMD=EMD(),
                        WT=WT())

normalization <- list(MM=MinMax(),
                      AN=AN())

sliding_window <- SW(window_len=5)
```

```r
# Defining modeling objects
ARIMA_model <- ARIMA()
CNN_model <- Tensor_CNN(sw=sliding_window,proc=list(norm=normalization[["MM"]]))
SVM_model <- SVM(sw=sliding_window,proc=list(norm=normalization[["MM"]]))
```

```r
#Defining evaluation objects
mse_eval <- MSE_eval()
```

```r
#=============== TESTS =================

#=========== ARIMA (baseline) =============
tspred_arima <- tspred(subsetting=data_subsetting,
                       modeling=ARIMA_model,
                       evaluating=list(MSE=mse_eval))
#Baseline
tspred_arima_run <- workflow(tspred_arima,data=data,prep_test=TRUE,onestep=TRUE,eval_fitness=FALSE)
```

```r
#=========== CNN (do not beat the baseline) =============
tspred_cnn <- tspred(subsetting=data_subsetting,
                     processing=NULL,
                     modeling=CNN_model,
                     evaluating=list(MSE=mse_eval))

tspred_cnn_run <- workflow(tspred_cnn,data=data,prep_test=TRUE,onestep=TRUE,eval_fitness=FALSE)
```

```r
#=========== CNN+EMD (do not beat the baseline) =============
tspred_cnn_proc <- tspred(subsetting=data_subsetting,
                     processing=list(EMD=splitting_based[["EMD"]]),
                     modeling=CNN_model,
                     evaluating=list(MSE=mse_eval))

tspred_cnn_proc_run <- workflow(tspred_cnn_proc,data=data,prep_test=TRUE,onestep=TRUE,eval_fitness=FALSE)
```

```r
#=========== SVM (do not beat the baseline) =============
tspred_svm <- tspred(subsetting=data_subsetting,
                     processing=NULL,
                     modeling=SVM_model,
                     evaluating=list(MSE=mse_eval))

tspred_svm_run <- workflow(tspred_svm,data=data,prep_test=TRUE,onestep=TRUE,eval_fitness=FALSE)
```

```r
#=========== SVM+EMD (beat the baseline) =============
tspred_svm_proc <- tspred(subsetting=data_subsetting,
                          processing=list(EMD=splitting_based[["EMD"]]),
                          modeling=SVM_model,
                          evaluating=list(MSE=mse_eval))

tspred_svm_proc_run <- workflow(tspred_svm_proc,data=data,prep_test=TRUE,onestep=TRUE,eval_fitness=FALSE)
```

```r
#=========== SVM+(BCT+EMD) (beat the baseline) =============
tspred_svm_proc_2 <- tspred(subsetting=data_subsetting,
                            processing=list(BCT=mapping_based[["BCT"]],
                                            EMD=splitting_based[["EMD"]]),
                            modeling=SVM_model,
                            evaluating=list(MSE=mse_eval))

tspred_svm_proc_2_run <- workflow(tspred_svm_proc_2,data=data,prep_test=TRUE,onestep=TRUE,eval_fitness=FALSE)
```

```r
MLM_tests <- list(tspred_cnn_run,tspred_cnn_proc_run,tspred_svm_run,tspred_svm_proc_run)

benchmarking <- benchmark(tspred_arima_run,MLM_tests,rank.by=c("MSE"))
```

```r
#================ Plot ==================

predictions <- data.frame()

models <- stringr::str_remove(names(benchmarking$ranked_tspred_objs), "MinMax-")
models <- stringr::str_remove(models, "Tensor_")
models <- stringr::str_replace(models, "-","+")

for(m in 1:length(benchmarking$ranked_tspred_objs)){
  
  model <- names(benchmarking$ranked_tspred_obj)[m]
  obj <- benchmarking$ranked_tspred_objs[[model]]
  if(!is.null(obj$pred$postp)) pred <- obj$pred$postp[[1]]
  else if(!is.null(obj$pred$raw)) pred <- obj$pred$raw[[1]]
  
  predictions <- rbind(predictions,cbind(time=981:1000,pred=pred,model=models[m]))
}
predictions$time <- as.numeric(predictions$time)
predictions$pred <- as.numeric(predictions$pred)
predictions$model <- factor(predictions$model,levels = models)

library(ggplot2)
library(RColorBrewer)
colors <- brewer.pal(5,"Set1")

ggplot(predictions[predictions$model %in% c("ARIMA","SVM","EMD+SVM"),], aes(x = time, y = pred, col=model)) +
  geom_line(data = CATS.cont[5], aes(x = 981:1000, y = V5), size=1.1, col="gray45", linetype = "dashed") +
  geom_line(size=1) +
  geom_point(size=2) +
  labs(x ="Observation", y = "", col="Model", shape="Model") +
  scale_colour_manual(values=colors[1:3])+
  theme_bw()

ggplot(predictions[predictions$model %in% c("ARIMA","CNN","EMD+CNN"),], aes(x = time, y = pred, col=model)) +
  geom_line(data = CATS.cont[5], aes(x = 981:1000, y = V5), size=1.1, col="gray45", linetype = "dashed") +
  geom_line(size=1) +
  geom_point(size=2) +
  labs(x ="Observation", y = "", col="Model") +
  scale_colour_manual(values=colors[c(2,4:5)])+
  theme_bw()
```