For the purpose of this tutorial, we assume that this R-package and its dependencies have already been installed following the instructions in the [README.md](https://github.com/FabbriniMarco/microbAIDeR#readme) file.  

You will find a set of example input files in the "example-data" folder of this repository. 

###  Have a look at the dataset
```R
#Set your working directory inside the "example data" folder
#If the "example data" folder is in the Downloads folder of your PC:
setwd( paste("/Users/", Sys.getenv("USERNAME"), "/Downloads/example data/", sep="") ) 

#Load the env file
env <- read.delim("env.tsv", header=T, row.names = 1, sep='\t')
env$Group = factor(env$Group, levels = c("Group 1", "Group 2"))
str(env)
```
```diff
# 'data.frame':	90 obs. of  7 variables:
#    $ Samplename: chr  "Sample.1" "Sample.2" "Sample.3" "Sample.4" ...
#    $ Group     : chr  "Group 1" "Group 2" "Group 1" "Group 1" ...
#    $ Param.1   : int  1 1 1 1 1 0 0 1 0 1 ...
#    $ Param.2   : int  0 1 0 0 0 0 1 0 0 0 ...
#    $ Param.3   : int  0 0 0 0 0 1 0 0 1 0 ...
#    $ Param.4   : int  0 0 0 0 1 0 0 0 0 0 ...
#    $ Param.5   : int  0 0 0 0 0 0 0 0 1 0 ...
#    $ MultiGroup: chr  "Alpha" "Alpha" "Alpha" "Alpha" ...
```

This example dataset includes 90 samples. We first focus on the Group variable, that equally divides the samples in two groups: Group 1 and Group 2.


### Alpha diversity

We can now load the alpha diversity data, output of a QIIME2 run.
The table consists of computed values of diversity for the 90 samples with the Shannon, Observed ASVs, and Faith's PD metrics.

```R
alpha <- read.delim("alpha.tsv", header=T, sep='\t', row.names = 1)
str(alpha)
```
``` diff
#'data.frame':	90 obs. of  3 variables:
#   $ shannon     : num  2.611 2.511 0.594 2.987 2.995 ...
#   $ observed_asv: int  71 66 4 9 62 47 8 66 15 68 ...
#   $ faith_pd    : num  1.17 1.72 1.55 1.45 1.33 ...
```

The primary function in this package is _compute_wilcoxon_and_plot()_.  
This function requires a data table with samples in columns and features in rows (in this case, different alpha diversity metrics). Samples must be grouped in a factor to conduct comparative analyses of each feature's distribution between groups (two or more). For each feature, the script computes pairwise Wilcoxon tests comparing the distribution among groups, generating boxplots using ggplot. The computed _p-values_ are adjusted for multiple comparisons using the method of choice (False Discovery Rate by default), and a corrected version of the _p-values_ and boxplots is returned. 
Let's examine an example:

```R
# Create a result folder where to store all the output of the tutorial
if(!dir.exists("Results")){dir.create("Results")}

# Check that the samples are aligned to the metadata table : in this way we ensure that the grouping variable is aligned to the feature values in alpha
all( rownames(alpha) == rownames(env) )

compute_wilcoxon_and_plot( data = as.data.frame( t(alpha) ), 
                           group = env$Group, 
                           taxlevel = "alpha", save.path = "./Results/alpha_diversity",
                           color.grouping = c("navajowhite", "salmon") )
```

The required argument for this function are:  
| Parameter | Meaning |
| --- | --- |
|**data** | The numeric data frame containing the alpha diversity values, with metrics on the rows and samples in the columns.
| **group** | The _factor_ indicating the grouping for the samples in alpha.
| **taxlevel** | This serves as a prefix for the name of the output files. Choose a name that best represents the data passed to the function.
| **save.path** | The directory path where the outputs will be saved. If the folder does not exist, it will be created.
| **color.grouping** | The colors assigned to each group in the boxplots. Provide as many colors as there are levels in the grouping factor. The colors will be assigned to the groups in the same order as they appear in the factor's levels.  
  
<br>
<br>
The command above will generate an output folder containing two PDF files and an Excel file, as follows:

``` diff
|-- alpha_diversity
|   |-- alpha_boxplot_wilcox_fdr.pdf
|   |-- alpha_boxplot_wilcox_uncorrected.pdf
|   `-- alpha_wilcoxon_pairwise.xlsx
```

The PDF files contain the boxplots, plotted by default in a 4x4 layout on each page. One PDF displays the significance with uncorrected _p-values_, while the other presents the corrected _p-values_ using False Discovery Rate (FDR). The conversion of _p-values_ into symbols is performed by the _sicFunction()_ function from this package, as follows:

| Symbol | Values |
| --- | --- |
| **** | p < 1e-04 |
| *** | p < 0.001 |
| ** | p < 0.01 |
| * | p < 0.05 |
| ° | p < 0.1 |

Example of the output plots: <br>
<img width="763" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/1b01b6cc-7766-45ab-a5d4-e055f6c4138f">

<br>
The Excel file "alpha_wilcoxon_pairwise.xlsx" comprises a primary sheet detailing the parameters passed to the function, along with four additional sheets delineating pairwise comparisons between groups based on Wilcoxon tests, including both uncorrected and corrected p-values. In the *_clean Excel sheets, blank cells are utilized to denote non-significant p-values, facilitating the readability of tables encompassing numerous comparisons and features.
<br>

Additional parameters can be passed to the function, so I recommend consulting the _help_ documentation to explore its full potential. For instance, since the function utilizes ggplot2, you can adjust plot margins, text size, and other custom parameters by passing arguments to the function. For example:

```R
compute_wilcoxon_and_plot( data = as.data.frame( t(alpha) ), 
                           group = env$Group, 
                           p.adjust.method = "bonferroni", 
                           taxlevel = "alpha_custom", save.path = "./Results/alpha_diversity",
                           color.grouping = c("navajowhite", "salmon"),
                           ggplot.margins = c(0.18, 1.18, 0.18, 0.6), 
                           text.y.size = 5,  height.graph = 3.5, width.graph = 4.5, text.y.title.size = 7,
                           signif.text.size = 3, 
                           additional.params = theme(panel.background = element_blank(), 
                                                     axis.text.x = element_blank(), axis.ticks.x = element_blank(),
                                                     panel.grid.major = element_line(colour = "grey90", linewidth = 0.38), 
                                                     legend.position = 'right', legend.key.size = unit(0.2, "cm"), 
                                                     legend.text = element_text(size = 5), legend.title = element_blank(), 
                                                     legend.background = element_blank(), legend.box.background = element_blank(),
                                                     panel.grid.minor = element_line(colour = "grey95", linewidth = 0.08))
)
```
Which returns the following plots:

<img width="520" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/342e7335-c9dd-4c7e-be75-46700ff8b8f8">

<br>
<br>
<br>

### Plot compositional data

This same function can be used to plot the distribution of the relative abundances of the taxa among the study groups. For example, let's imagine to have a clean filtered OTU table at the genus level:

```R
genera <- read.delim("genera_example.tsv", header=T, row.names = 1, sep='\t')
all( colnames(genera) == rownames(env) )

compute_wilcoxon_and_plot( data = genera, 
                           group = env$Group, 
                           p.adjust.method = "fdr", 
                           taxlevel = "L6", save.path = "./Results/Compositional",
                           color.grouping = c("navajowhite", "salmon"), plot.not.sig = TRUE )
```
This will create a new folder inside the _Results_ folder, as such:

```diff
|-- Compositional
|   |-- L6_boxplot_wilcox_fdr.pdf
|   |-- L6_boxplot_wilcox_uncorrected.pdf
|   `-- L6_wilcoxon_pairwise.xlsx
|-- alpha_diversity
|   |-- alpha_boxplot_wilcox_fdr.pdf
|   |-- alpha_boxplot_wilcox_uncorrected.pdf
|   |-- alpha_custom_boxplot_wilcox_fdr.pdf
|   |-- alpha_custom_boxplot_wilcox_uncorrected.pdf
|   |-- alpha_custom_wilcoxon_pairwise.xlsx
|   `-- alpha_wilcoxon_pairwise.xlsx
```
Note that the plots within the PDF file are arranged based on significance. In this scenario, a plot is generated for all genera even if no significant comparisons were detected due to the ```plot.not.sig = TRUE``` argument being specified. Furthermore, a more sophisticated representation can be achieved by fine-tuning the input parameters of the function:

```R
compute_wilcoxon_and_plot( data = genera, 
                           group = env$Group, 
                           p.adjust.method = "fdr", 
                           taxlevel = "L6_custom", save.path = "./Results/Compositional",
                           color.grouping = c("navajowhite", "salmon"), plot.not.sig = FALSE,
                           nrow.graph = 2, ncol.graph = 3, jitter.pch = 24,
                           additional.params = theme(panel.background = element_blank(), 
                                                     axis.text.x = element_blank(), axis.ticks.x = element_blank(),
                                                     axis.title.y = element_text(size = 5, face = "italic"),
                                                     panel.grid.major = element_line(colour = "grey90", linewidth = 0.38), 
                                                     legend.position = 'right', legend.key.size = unit(0.2, "cm"), 
                                                     legend.text = element_text(size = 5), legend.title = element_blank(), 
                                                     legend.background = element_blank(), legend.box.background = element_blank(),
                                                     panel.grid.minor = element_line(colour = "grey95", linewidth = 0.08) )
)
```
<img width="627" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/14b6276d-b2cd-4edb-b3ac-1eec7180bfd7">

<br>
<br>

### Two-group associations with Volcano plots

In the case of a two-group study, the _compute_wilcoxon_and_plot()_ function would generate many tiny 2-boxplot graphs, which might be cumbersome, especially if there are several significant differences. To address this issue, since microbAIDeR 0.2.0, we introduced the function _compute_volcano_plots()_. This function accepts the same input data as the _compute_wilcoxon_and_plot()_ function but produces a single volcano plot, illustrating the Log-Fold change (with natural logarithm) of each taxon between the two groups. <br>
Let's look at an example:


```R
compute_volcano_plots(data = genera,
                      group = env$Group,
                      taxlevel = "L6", 
                      save.path = "./Results/Compositional")
```
The function produces two output files:<br>

* A PDF file containing two volcano plots. The left plot shows uncorrected Wilcoxon _p-values_, while the right one displays _p-values_ adjusted for multiple comparisons using FDR (False Discovery Rate) by default.
* An Excel file containing tables for all taxa, including uncorrected and corrected _p-values_ for the two-group comparison, as well as the average and Standard Error of the Mean (SEM) relative abundance in each group. This output mirrors the one produced by the _compute_wilcoxon_and_plot()_ function when a two-group factor is supplied.<br>

Here the graphical output of the function above:

![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/4b0a11f3-4b50-4a1d-9c81-dc53812ff01b)

<br>

<br>

###  Multiple group testing 

Now let's consider the MultiGroup column of our env file to group our samples into four groups: Alpha, Beta, Gamma, and Delta. While we can still use the _compute_wilcoxon_and_plot()_ function, the volcano plot may not be suitable (except for two-group comparisons only). Since microbAIDeR 0.2.0, it's possible to specify a list of pairwise levels to select the comparisons to be tested with Wilcoxon tests. Prior to this version, all pairwise comparisons were conducted using the _pairwise.wilcox.test()_ function, potentially resulting in the plotting of unwanted comparisons and over-correction of p-values. Let's explore how to specify only selected comparisons for the function. Suppose we only want to make these comparisons (for some reason):

| Group | Group |
| --- | --- |
| Alpha | Beta |
| Alpha | Gamma |
| Alpha | Delta |
| Beta | Gamma |
| Beta | Delta |

```R
# Set the grouping factor
env$MultiGroup <- factor(env$MultiGroup, levels=c("Alpha", "Beta", "Gamma", "Delta"))

# Define a list of the pairwise comparisons
comp_list <- list(
   c("Alpha", "Beta"),
   c("Alpha", "Gamma"),
   c("Alpha", "Delta"),
   c("Beta", "Gamma"),
   c("Beta", "Delta")
)
print(comp_list)
```

```diff
#[[1]]
#[1] "Alpha" "Beta" 

#[[2]]
#[1] "Alpha" "Gamma"

#[[3]]
#[1] "Alpha" "Delta"

#[[4]]
#[1] "Beta"  "Gamma"

#[[5]]
#[1] "Beta"  "Delta"

```
```R
compute_wilcoxon_and_plot( data = genera,
                           group = env$MultiGroup,
                           p.adjust.method = "fdr",
                           taxlevel = "L6_Multi", 
                           save.path = "./Results/Compositional",
                           color.grouping = c("#219ebc", "#023047","#ffb703","#d62828" ),
                           comparison.list = comp_list)
```

Here an example of the outputs from the uncorrected P-values PDF file:<br>
![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/aca63e2d-91a5-4d93-90e1-53e433cbc51f)
![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/00267d95-921e-429a-ab00-22ed8d1d7d11)
<br>And in the FDR corrected ones only _Parabacteroides_ results significant, for the Beta-vs-Delta comparison:
![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/a23f6d27-b15c-45ea-963c-878440b2f51c)

<br>
With a multiple-group analysis, the tabular output of the p-values becomes more and more handy compared to the tidy output table of microbAIDeR version <0.2.0. The uncorrected and fdr sheets report all the pairwise comparison p-values, as well as Mean and Standard Error of the Mean (SEM) values in each group: <br>

![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/3463976f-0c19-4ede-b481-c1d0ed40e108)


For a prompt identification of significant comparisons, the _uncorrected\_clean_ and _fdr_clean_ sheets carry blank cells in correspondence of non-significant p-values. Here a partial screenshot of the _uncorrected\_clean_ :<br>

![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/71db0179-b3d6-499c-bd1a-2695bb3a3111)


<br><br>
If no comparison list is supplied to the function (or if set to NULL), multiple comparisons are performed among all possible pairwise combinations of the group factor.

```R
compute_wilcoxon_and_plot( data = genera,
                           group = env$MultiGroup,
                           p.adjust.method = "fdr",
                           taxlevel = "L6_NoCompList", 
                           save.path = "./Results/Compositional",
                           color.grouping = c("#219ebc", "#023047","#ffb703","#d62828" ) )
```
As you can see from the plot below, the comparison between Gamma and Delta has been computed as well:
![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/c8fa2283-1eeb-4646-8597-1b8832d91b9e)
![image](https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/7a738d56-1433-4c85-92cf-be069db5e74f)

<br>
<br>
Remember that the Wilcoxon tests conducted by default are not paired, thus if you're working with matched pairs or before/after samples, or repeated measures consider setting the paired argument to TRUE after consulting the function's help section. <br>

```R
?compute_wilcoxon_and_plot
```

***
### Conduct beta diversity analyses with PCoA plots <br>
In this section, we will utilize the second main function of **microbAIDeR**: _compute_beta_diversity()_
This function requires as input the distance matrix of beta diversity, which can be computed either by QIIME2 or by the user. The input can be provided directly by specifying the path to the _beta_diversity_ folder produced by the **qiime2_multipipeline** script (to be released soon - stay tuned!) with the _beta.folder.path_ argument or providing single distance matrix files with the _manual.beta.path_ argument.
Alternatively, you can adapt your output to match the required format for the automated _beta.folder.path_ by organizing the beta diversity distance matrix exactly according to the specified hierarchy and file names, as such:

```diff
|-- beta_diversity
|   |-- braycurtis
|   |   `-- distance-matrix.tsv
|   |-- jaccard
|   |   `-- distance-matrix.tsv
|   |-- unweighted_unifrac
|   |   `-- distance-matrix.tsv
|   `-- weighted_unifrac
|       `-- distance-matrix.tsv
```

The function can accept a beta diversity distance matrix with a higher number of samples than the ones to be considered in the analysis. For this purpose, the _sample.list_ argument requires a _character_ vector specyfing the sample names that will be used to subset and order each distance matrix provided. <br>
The function computes a MDS with the **capscale** function from the [vegan](https://github.com/vegandevs/vegan) R package. Then a series of possible PCoA plots in SVG format are produced:
| Argument | Product |
| --- | --- |
| by default | Basic plot only representing each sample as a dot |
| spiders = TRUE | Basic plot with spiders plotted with the _ordispider_ function |
| ellipses = TRUE | Basic plot with ellipses computed with the SE method (_kind = "se"_)plotted with the _ordiellipse_ function at the specified confidence interval |
| ellipse.focus = TRUE | Basic plot with ellipses as above but with tinier points, to increase the focus on the ellipses (good for dataset with lots of samples) |
| ellipse.fill = TRUE | Basic plot with ellipses with dense color fill |

The differences in sample distribution between groups are tested with the [pairwise.adonis()](https://github.com/pmartinezarbizu/pairwiseAdonis) function, providing an excel file with both corrected and uncorrected _p-values_.
In addition, the intra-group beta diversity variance is computed considering the lower.tree of the beta diversity matrix for each group. Differences in intra-group values are tested and Range, IQR and variance are plotted in a PDF file.
<br>
Let's have a look at an example code:
```R
compute_beta_diversity(beta.folder.path = "./beta_diversity/", 
                       save.path = "./Results/Betadiv",
                       group = env$Group,
                       sample.list = rownames(env) , 
                       ellipses = TRUE, ellipse.focus = TRUE, ellipse.fill = TRUE, ellipse.alpha = 40, 
                       color.grouping = c("navajowhite", "salmon") )
```
The produced files are: <br>

``` diff
|-- Betadiv
|   |-- beta_adonis.xlsx
|   |-- beta_variance.xlsx
|   |-- braycurtis.svg
|   |-- braycurtis_ellipse.svg
|   |-- braycurtis_ellipse_fill.svg
|   |-- braycurtis_ellipse_focus.svg
|   |-- intragroup_variance.pdf
|   |-- jaccard.svg
|   |-- jaccard_ellipse.svg
|   |-- jaccard_ellipse_fill.svg
|   |-- jaccard_ellipse_focus.svg
|   |-- unweighted_unifrac.svg
|   |-- unweighted_unifrac_ellipse.svg
|   |-- unweighted_unifrac_ellipse_fill.svg
|   |-- unweighted_unifrac_ellipse_focus.svg
|   |-- weighted_unifrac.svg
|   |-- weighted_unifrac_ellipse.svg
|   |-- weighted_unifrac_ellipse_fill.svg
|   `-- weighted_unifrac_ellipse_focus.svg
```
<br>
I encourage you to explore all the arguments that can be passed to this function by consulting its _help_ documentation and examining all the outputs. The produced plots are useful for an initial exploration of the data, enabling the creation of tailored, publication-grade plots for the desired metric.

<br>
Here, an example of the plots produced above for the Weighted UniFrac distance metric:<br>


<img width="289" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/7c5cfd88-1f7f-404b-b6e2-a0dfa4e2c100">
<img width="289" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/393aa268-ff8f-40a7-ac5c-860508ae26be">
<img width="289" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/10fc0ab0-3085-4f92-b86d-e2ae5f2a6d8e">
<img width="289" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/68fbe4cc-0916-4b54-bab4-7a1deb47eddc">



### Correlation made easy

Another main function of this R-package is _correlation_custom()_. This function accepts two tables as input, one with feature data (microbiota relative abundances) and one with parameter data (metadata such as biochemical or environmental measures) to be correlated. <br>
Both tables need to carry the sample names in the rownames so that  ``` rownames(feature_data) == rownames(parameter_data) ```. <br>
The function computes correlation coefficients and _p-values_ between all features and all parameters. The parameters can be either continuous values (for which Pearson, Kendall and Spearman correlations can be implemented) or binary values (for which a Point-Biserial correlation will be used).<br>
The coefficient values and uncorrected _p-values_ are filtered according to a specified threshold (default = 0.05), then _p-values_ are corrected with the method passed to the _p.adjust.method_ argument (default is FDR) and only corrected significant correlations are retained. Lastly, correlations are filtered according to a minimum absolute value of the correlation coefficient (default = 0.3). <br>
All the paired tables of coefficients and _p-values_ at the different steps (uncorrected significant, corrected significant, corrected and strong significant) are returned to the user as an output list. <br>
<br>
Let's first have a look at the script and explore the outputs hand-on:

```R
# Test a BINARY parameter against our continuous feature data
# The env data.frame contains several binary parameters thaat we can use for the purpose of this function

binary_outs <- correlation_custom( feature_data =as.data.frame(t(genera)) ,
                                   parameter_data = env[,grep("^Param", colnames(env))], 
                                   is.binary.parameter = TRUE )
str(binary_outs)
```
```diff
# List of 4
# $ uncorr_correlation   :'data.frame':	53 obs. of  5 variables:
      # ..$ Param.1: num [1:53] 0.0768 -0.1056 0.1569 -0.0118 0.1187 ...
      # ..$ Param.2: num [1:53] 0.01221 -0.09879 0.00759 -0.11372 -0.09126 ...
      # ..$ Param.3: num [1:53] -0.1059 0.21636 -0.11127 -0.00591 -0.08288 ...
      # ..$ Param.4: num [1:53] 0.2297 -0.0916 -0.1954 -0.1364 0.2521 ...
      # ..$ Param.5: num [1:53] 0.0383 0.2141 0.2317 0.3276 -0.069 ...
# $ uncorr_pvalues       :'data.frame':	53 obs. of  5 variables:
      # ..$ Param.1: num [1:53] 0.472 0.322 0.14 0.912 0.265 ...
      # ..$ Param.2: num [1:53] 0.909 0.354 0.943 0.286 0.392 ...
      # ..$ Param.3: num [1:53] 0.3205 0.0405 0.2964 0.9559 0.4374 ...
      # ..$ Param.4: num [1:53] 0.0294 0.3904 0.065 0.1999 0.0165 ...
      # ..$ Param.5: num [1:53] 0.71988 0.04274 0.02802 0.00162 0.518 ...
# $ corrected_correlation:'data.frame':	15 obs. of  1 variable:
      # ..$ Param.3: num [1:15] 0.339 0.276 0.267 0.276 0.282 ...
# $ corrected_pvalues    :'data.frame':	15 obs. of  1 variable:
      # ..$ Param.3: num [1:15] 0.037 0.037 0.0418 0.037 0.037 ...
```
```R
# We can plot the result with ggcorrplot, for example
#install.packages("ggcorrplot")
library(ggcorrplot)

svg("Results/corrplot_binary_uncorr_example.svg", width = 9, height = 10)
ggcorrplot( corr = binary_outs$uncorr_correlation , 
            p.mat = as.matrix(binary_outs$uncorr_pvalues), 
            insig="blank", method = "circle",
            outline.color = "seashell3", lab = TRUE, lab_size = 2.1,
            sig.level = 0.05, tl.cex = 9, 
            colors = c("lightgoldenrod2", "#ffffff", "#5171a1") )
graphics.off()


svg("Results/corrplot_binary_fdr_example.svg", width = 9, height = 10)
ggcorrplot( corr = binary_outs$corrected_correlation , 
            p.mat = as.matrix(binary_outs$corrected_pvalues), 
            insig="blank", method = "circle",
            outline.color = "seashell3", lab = TRUE, lab_size = 2.1,
            sig.level = 0.05, tl.cex = 9, 
            colors = c("lightgoldenrod2", "#ffffff", "#5171a1") )
graphics.off()

# Test CONTINUOUS parameters against our continuous feature data
cont <- read.delim("./continuous_variables.tsv", header=TRUE, row.names=1, sep='\t')

cont_outs <- correlation_custom( feature_data = as.data.frame(t(genera)) ,
                                 parameter_data = cont, 
                                 corr.method = "spearman", p.adjust.method = "bonferroni" )

svg("Results/corrplot_cont_bonferroni_example.svg", width = 4, height = 4)
ggcorrplot( corr = cont_outs$corr_strong_correlation , 
            p.mat = as.matrix(cont_outs$corr_strong_pvalues), 
            insig="blank", method = "circle",
            outline.color = "seashell3", lab = TRUE, lab_size = 2.1,
            sig.level = 0.05, tl.cex = 9, 
            colors = c("lightgoldenrod2", "#ffffff", "#3111d1") )
graphics.off()
```

<br>
As you can see, the output of the function, regardless of the parameter data being continuous or binary, is a list. The list contains up to 3 coupled tables of coefficients and p-values. If you see less items within your list it means that probably no correlation passed the filtering step. 
<br>

```
> cor_out
 $ uncorr_correlation
   [1]  #Table of correlation coefficient filtered to retain only comparisons with significant (p < 0.05) uncorrected p-values

 $ uncorr_pvalues
   [1]  #Table of uncorrected p-values filtered to retain only significant comparisons (p < 0.05)

 $ corrected_correlation
   [1]  #Table of correlation coefficient filtered to retain only comparisons with significant (p < 0.05) corrected p-values

 $ corrected_pvalues
   [1]  #Table of multiple comparison adjusted p-values filtered to retain only significant comparisons (corrected p < 0.05)

 $ corr_strong_correlation
   [1]  #Table of correlation coefficient filtered to retain only significant comparisons (corrected p < 0.05) and |coeff| > min.corr.threshold

 $ corr_strong_pvalues
   [1]  #Table of multiple comparison adjusted p-values filtered to retain only significant comparisons (corrected p < 0.05) and |coeff| > min.corr.threshold
```

This is a visual example of the output plots from the code above: <br>
<br>

<img width="644" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/86662182-187e-4657-8351-1cd2b8287a2b">
<img width="289" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/a28aee23-fcac-420d-b22f-be3bf25ea113">

<br>
<br>

Thank you for following this tutorial!
<br>
For any query email the developer: m.fabbrini@unibo.it


***

<br>
<br>
Last edit: 11-04-2024 <br>
Tested on: microbAIDeR v0.2.0