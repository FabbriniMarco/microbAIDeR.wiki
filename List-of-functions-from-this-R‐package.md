This is a list of all the functions part of this R-package as of v0.1.1:<br>

| Function | Description |
| --- | --- |
| _microbAIDeR_install_dependancies_ | Install the dependancies required by microbAIDeR R-package |
| _tokenize_ | Convert a factor into an indexed positional vector based on the vector's level |
| _one_hot_encode_ | Convert a factor in a one-hot-encoded **data.frame** object |
| _amp_up_models_ | Control multi-threading for several ML functions (e.g. _caret_ package) |
| _tidify_ | x |
| _sigFunc_ | x |
| _addSheet_ | x |
| _process_pairwise_wilcoxon_ | x |
| _compute_wilcoxon_and_plot_ | x |
| _compute_beta_diversity_ | x |
| _firstup_ | x |
| _normalize_ | x |
| _inc_ | x |
| _align_legend_ | x |
| _is.nan.data.frame_ | x |
| _distr.stats_ | x |
| _sem_ | x |
| _se.avg_ | x |
| _flattenCorrMatrix_ | x |
| _correlation_custom_ | x |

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

<br> <br>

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

