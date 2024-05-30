This is a list of all the functions part of this R-package as of v0.2.1:<br>

| Function | Description |
| --- | --- |
| _microbAIDeR_install_dependancies_ | Install the dependancies required by microbAIDeR R-package |
| _check_and_load_package_ | Utilized by the microbAIDeR function to confirm the presence of the package at each function startup |
| [_tokenize_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#1-tokenize) | Convert a factor into an indexed positional vector based on the vector's level |
| [_one_hot_encode_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#2-one_hot_encode) | Convert a factor in a one-hot-encoded **data.frame** object |
| [_amp_up_models_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#2-amp_up_models) | Control multi-threading for several ML functions (e.g. _caret_ package) |
| [_tidify_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#4-tidify) | Quickly convert a tabular **data.frame** object in tidy **data.frame** |
| [_sigFunction_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#5-sigfunction) | Convert a **numeric** P-value into symbolic pinpoint |
| _addSheet_ | Add an excel sheet to a previously created excel workbook - with [openxlsx ](https://github.com/ycphs/openxlsx)|
| [_process_pairwise_wilcoxon_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#6-process_pairwise_wilcoxon) | Extract pairwise comparisons and P-values from the output of _pairwise.wilcox.test()_ function |
| [_compute_wilcoxon_and_plot_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#7-compute_wilcoxon_and_plot) | Quickly perform pairwise Wilcoxon test between groups starting from a data.frame object and produce boxplots |
| [_compute_beta_diversity_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#8-compute_beta_diversity) | Quickly compute MDS analyses starting from beta diversity matrices output of the QIIME2 pipeline |
| [_firstup_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#9-firstup) | Set the first letter of a string to MAIUSC |
| [_normalize_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#10-normalize) | Normalize a vector of value setting the highest to 1 and the other proportionally |
| [_inc_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#11-inc) | Increment a variable by a chosen amount |
| _mkdir_| Create a folder if it doesn't already exists |
| [_align_legend_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#12-align_legend) | Center legend title to legend items in a ggplot2 plot |
| [_is.nan.data.frame_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#13-isnandataframe) | Extend the is.nan() function to data.frame objects |
| [_distr.stats_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#14-distrstats) | Quickly have a look at the distribution of your data |
| [_sem_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#15-sem) | Compute standard error of the mean |
| [_se.median_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#16-semedian) | Compute the standard error of the median |
| [_flattenCorrMatrix_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#17-flattencorrmatrix) | Transforms a squared correlation matrix with a squared _p-values_ matrix in a single **data.frame** object |
| [_correlation_custom_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#18-correlation_custom) | Make correlation easier for continuous-vs-continuous distribution and continuous-vs-binary ones |
| [_scaling.manual_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#19-scalingmanual) | Scale a vector of data to fit an interval of values |
| [_compute_volcano_plots_](https://github.com/FabbriniMarco/microbAIDeR/wiki/List-of-functions-from-this-R%E2%80%90package#20-compute_volcano_plots) | For a two-group study, an alternative to _compute_wilcoxon_and_plot()_ that conducts the same Wilcoxon testing but with a more concise plotting approach (a single volcano plot instead of individual boxplots for each feature) |

<br>

***


<br>
Examples of some useful functions:<br>

## 1. _tokenize()_

<br>

```R
print(my_factor) 
``` 

``` diff
# [1] Three Two   Two   Three Two   One   One   Three Two   Three
# [11] One   One   Three One   Two
# Levels: One Two Three
```
```R
tokenize(my_factor)
``` 
``` diff
# [1] 3 2 2 3 2 1 1 3 2 3 1 1 3 1 2
```

<br>
<br>

## 2. _one_hot_encode()_

<br>

```R
print(my_factor)
```

```diff
# [1] Three Two   Two   Three Two   One   One   Three Two   Three
# [11] One   One   Three One   Two
# Levels: One Two Three
```

```R
one_hot_encode(b)
```

```diff
#     One Two Three
# 1    0   0     1
# 2    0   1     0
# 3    0   1     0
# 4    0   0     1
# 5    0   1     0
# 6    1   0     0
# 7    1   0     0
# 8    0   0     1
# 9    0   1     0
# 10   0   0     1
# 11   1   0     0
# 12   1   0     0
# 13   0   0     1
# 14   1   0     0
# 15   0   1     0
```

<br>
<br>

## 2. _amp_up_models()_

<br>

```R
# Example on a 20 threads system to use 40% of system horsepower
amp_up_models(core_fraction = 0.4)
```

```diff
# Loading the required package: foreach
# Loading the required package: iterators
# Model amped and ready to go with: 8 cores.
```

```R
# Enable the use of parallel computation setting allowParallel argument to TRUE
model_rf <- caret::train(outcome ~ ., data = training_set, 
                  method='rf', metric='Accuracy',
                  preProcess = preProcess, trControl=trControl,
                  ntree = tree_iter, keep.forest=TRUE, importance=TRUE, 
                  allowParallel = TRUE, 
                  verboseIter = TRUE) 
```

<br>
<br>

## 4. _tidify()_

<br>
This is probably the most useful side-function of this R-package for the ggplotters!  
<br>  
<br>

```R
a = data.frame( A=c(1,3,4,5), B=c(2,3,4,6), C=c(2,3,5,7))
rownames(a) = c("Line1", "Line2", "Line3", "Line4")
print(a)
```
```diff
#       A B C
# Line1 1 2 2
# Line2 3 3 3
# Line3 4 4 5
# Line4 5 6 7
```

```R
tidify(a, as.numeric = TRUE)
```

```diff
#    rowname colname value
# 1    Line1       A     1
# 2    Line2       A     3
# 3    Line3       A     4
# 4    Line4       A     5
# 5    Line1       B     2
# 6    Line2       B     3
# 7    Line3       B     4
# 8    Line4       B     6
# 9    Line1       C     2
# 10   Line2       C     3
# 11   Line3       C     5
# 12   Line4       C     7
```

<br>
<br>

## 5. _sigFunction()_

<br>

```R
sigFunction(0.3)
```
```diff
# [1] NA
```
```R
sigFunction(0.1)
```
```diff
# [1] "°"
```
```R
sigFunction(0.06)
```
```diff
# [1] "°"
```
```R
sigFunction(0.05)
```
```diff
# [1] "*"
```
```R
sigFunction(0.03)
```
```diff
# [1] "*"
```
```R
sigFunction(0.01)
```
```diff
# [1] "**"
```
```R
sigFunction(0.007)
```
```diff
# [1] "**"
```
```R
sigFunction(0.001)
```
```diff
# [1] "***"
```
```R
sigFunction(0.0005)
```
```diff
# [1] "***"
```
```R
sigFunction(0.0001)
```
```diff
# [1] "****"
```
```R
sigFunction(2.3e-14)
```
```diff
# [1] "****"
```
```R
#Apply the conversion to a numeric vector of P-values
p_list = c(0.3, 0.1, 0.06, 0.05, 0.03, 0.01, 0.005, 0.001, 0.0001, 1.3e-10)
sapply(p_list, sigFunction)
```
```diff
# [1] NA     "°"     "°"    "*"    "*"    "**"    "**"   "***"   "****"  "****"
```

<br>
<br>

## 6. _process_pairwise_wilcoxon()_

<br>

```R
a = pairwise.wilcox.test( as.numeric(table[1,]), group, method="bonferroni")
class(a)
```
```diff
# [1] "pairwise.htest"
```

```R
print(a)
```
```diff
#   Pairwise comparisons using Wilcoxon rank sum test with continuity correction

# data:  as.numeric(table[1, ]) and group

#          Uninfected Mild    Moderate Severe
# Mild     0.6230     -       -        -
# Moderate 1.1e-08    < 2e-16 -        -
# Severe   1.0e-08    < 2e-16 0.6230   -
# Dead     0.0032     5.6e-07 0.2111   0.1266

#P value adjustment method: bonferroni
```
```R
# Use the function only to retrieve significant comparisons.
process_pairwise_wilcoxon(a, onlysig = TRUE)
```
```diff
#               Comparison Wilcox.pvalue
# 1 Moderate vs Uninfected  1.121082e-08
# 2       Moderate vs Mild  4.277167e-22
# 3   Severe vs Uninfected  1.030190e-08
# 4         Severe vs Mild  1.105551e-21
# 5     Dead vs Uninfected  3.168674e-03
# 6           Dead vs Mild  5.629542e-07
```
```R
# Keep also non-significant comparisons
process_pairwise_wilcoxon(a, onlysig = FALSE)
```
```diff
#                Comparison Wilcox.pvalue
# 1      Mild vs Uninfected  6.229920e-01
# 2  Moderate vs Uninfected  1.121082e-08
# 3        Moderate vs Mild  4.277167e-22
# 4    Severe vs Uninfected  1.030190e-08
# 5          Severe vs Mild  1.105551e-21
# 6      Severe vs Moderate  6.229920e-01
# 7      Dead vs Uninfected  3.168674e-03
# 8            Dead vs Mild  5.629542e-07
# 9        Dead vs Moderate  2.110720e-01
# 10         Dead vs Severe  1.266130e-01
```

<br>
<br>

## 7. _compute_wilcoxon_and_plot()_

<br>
For an example of the use of this function please refer to the 16S rRNA tutorial.

<br>
<br>

## 8. _compute_beta_diversity()_

<br>
For an example of the use of this function please refer to the 16S rRNA tutorial.

<br>
<br>

## 9. _firstup()_

<br>

```R
firstup("my text")
```

```diff
# [1] "My text"
```

```R
some_more_text = c("this", "is", "some", "more", "text")
sapply( some_more_text, firstup )
```

```diff
#   this     is   some   more   text
# "This"   "Is" "Some" "More" "Text"
```

<br>
<br>


## 10. _normalize()_

<br>

```R
a <- runif(10, min = 0.2, max = 123)
print(a)
```

```diff
# [1] 60.333382 57.381081 38.889767  3.020177  3.543527 17.908551 48.452833 76.978163 84.090733 31.044141
```

```R
normalize(a)
```

```diff
# [1] 0.706954631 0.670538195 0.442449048 0.000000000 0.006455485 0.183647123 0.560408835 0.912266908 1.000000000 0.345673756
```

<br>
<br>

## 11. _inc()_

<br>

```R
a = 1
for ( cycles in 1:10){ inc(a, increment = 1) }
# This is equivalent to: for ( cycles in 1:10){ a = a + 1 }
print(a)
```
```diff
# [1] 11
```
```R
inc(a)
print(a)
```
```diff
[1] 12
```
```R
inc(a, increment = 0.3)
print(a)
```
```diff
# [1] 12.3
```

<br>
<br>

## 12. _align_legend()_

<br>

```R
data("mtcars")
a <- microbAIDeR::tidify(mtcars[,1:2])

b <- ggplot(data=a, aes(x=rowname, y=colname, fill=value))+
    geom_tile()+
    scale_fill_distiller(palette = "OrRd", direction = 1)+
    labs(x="", y="", fill="This is really\na long title for \na legend!")

cowplot::ggdraw(b)
```

<img width="451" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/22e9827f-b890-4292-b937-aafe9a26f5c3">

```R
ggdraw( align_legend(b) )
```
<img width="347" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/21721f4f-1922-4c33-92e2-f078b92cb5cd">
<br>
Note that the legend title is now centered respect to the legend key and key labels.


<br>
<br>

## 13. _is.nan.data.frame()_

<br>

```R
a = c(2, 6, 4, NaN, 2, 1, 0)
b = c(1, 7, 3, 56, NaN , 1, 2)
mydf = data.frame(a, b)
print(mydf)
```
```diff
#     a   b
# 1   2   1
# 2   6   7
# 3   4   3
# 4 NaN  56
# 5   2 NaN
# 6   1   1
# 7   0   2

```R
is.nan.data.frame(mydf)
```
```diff
#          a     b
# [1,] FALSE FALSE
# [2,] FALSE FALSE
# [3,] FALSE FALSE
# [4,]  TRUE FALSE
# [5,] FALSE  TRUE
# [6,] FALSE FALSE
# [7,] FALSE FALSE
```
```R
mydf[is.nan.data.frame(mydf)] = "HERE_IT_IS"
print(mydf)
```
```diff
#            a          b
# 1          2          1
# 2          6          7
# 3          4          3
# 4 HERE_IT_IS         56
# 5          2 HERE_IT_IS
# 6          1          1
# 7          0          2
```

<br>
<br>

## 14. _distr.stats()_

<br>

```R
distrib = runif(300, min = 0, max = 1)
distr.stats(distrib)
```
```diff
# $mean
#  [1] 0.5071967

# $SD
#  [1] 0.2792346

# $SEM
#  [1] 0.01612162

# $median
#  [1] 0.5045009

# $iqr
#  [1] 0.4405633

# $SEMed
#  [1] 0.03187885
```

<br>
<br>

## 15. _sem()_

<br>
Compute the standard error of the mean (average!)

```R
distrib = runif(200, min = 3, max = 6)
sem(distrib)
```
```diff
[1] 0.06085993
```
<br>
<br>


## 16. _se.median()_

<br>
Compute the standard error of the median

```R
distrib = runif(200, min = 3, max = 6)
se.median(distrib)
```
```diff
# [1] 0.1346104
```

<br>
<br>

## 17. _flattenCorrMatrix()_

<br>

```R
library(Hmisc)
data(mtcars)

corr_output = rcorr( as.matrix(mtcars) )

head(corr_output$r)
```
```diff
#             mpg        cyl       disp         hp       drat         wt        qsec         vs         am       gear       carb
# mpg   1.0000000 -0.8521620 -0.8475514 -0.7761684  0.6811719 -0.8676594  0.41868403  0.6640389  0.5998324  0.4802848 -0.5509251
# cyl  -0.8521620  1.0000000  0.9020329  0.8324475 -0.6999381  0.7824958 -0.59124207 -0.8108118 -0.5226070 -0.4926866  0.5269883
# disp -0.8475514  0.9020329  1.0000000  0.7909486 -0.7102139  0.8879799 -0.43369788 -0.7104159 -0.5912270 -0.5555692  0.3949769
# hp   -0.7761684  0.8324475  0.7909486  1.0000000 -0.4487591  0.6587479 -0.70822339 -0.7230967 -0.2432043 -0.1257043  0.7498125
# drat  0.6811719 -0.6999381 -0.7102139 -0.4487591  1.0000000 -0.7124406  0.09120476  0.4402785  0.7127111  0.6996101 -0.0907898
# wt   -0.8676594  0.7824958  0.8879799  0.6587479 -0.7124406  1.0000000 -0.17471588 -0.5549157 -0.6924953 -0.5832870  0.4276059
```
```R
flattened = flattenCorrMatrix( corr_output$r, corr_output$P )

head(flattened)
```
```diff
#    row column        cor            p
# 1  mpg    cyl -0.8521620 6.112688e-10
# 2  mpg   disp -0.8475514 9.380328e-10
# 3  cyl   disp  0.9020329 1.803002e-12
# 4  mpg     hp -0.7761684 1.787835e-07
# 5  cyl     hp  0.8324475 3.477861e-09
# 6 disp     hp  0.7909486 7.142679e-08
```

<br>
<br>


## 18. _correlation_custom()_

<br>
For an example of the use of this function please refer to the 16S rRNA tutorial.

<br>
<br>

## 19. _scaling.manual()_

<br>

```R
distrib = runif(20, min = 3, max = 6)
distrib
```

```diff
# [1] 5.846163 5.350342 4.624601 4.048783 3.281904 4.335436 3.680077 4.025879 3.828067 5.104560 3.540106 4.475808 3.441325 4.030834 5.735098
# [16] 4.463539 3.435960 4.212136 5.746419 4.392540
```

```R
scaling.manual(distrib, range.min = 2, range.max = 33)
```

```diff
# [1] 33.000000 27.005882 18.232217 11.271001  2.000000 14.736424  6.813624 10.994116  8.602706 24.034570  5.121469 16.433417  3.927282
# [14] 11.054007 31.657307 16.285090  3.862423 13.245823 31.794160 15.426768
```

<br>
<br>

## 20. _compute_volcano_plots()_

<br>
For an example of the use of this function please refer to the 16S rRNA tutorial.

<br>
<br>
