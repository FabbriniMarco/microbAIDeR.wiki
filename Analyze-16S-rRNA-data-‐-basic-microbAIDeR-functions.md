For the purpose of this tutorial, we assume that this R-package and its dependencies have already been installed following the instructions in the [README.md](https://github.com/FabbriniMarco/microbAIDeR#readme) file.  

We will use some example input files already provided in the package.
You can also look at the files in the [inst/example_data](https://github.com/FabbriniMarco/microbAIDeR/tree/6b381d42cd712d1bee785f5e2145ffcdcbd75a5c/inst/example_data) folder of this repository. 

###  Have a look at the dataset
```R
#Load the package and install all of the dependancies (if not already done)
library(microbAIDeR)
microbAIDeR_install_dependancies()

#In this examply we will load the required tables using the system.file() function, however during your analyses you can provide the local files in your pc passing the path as a string argument.

#Load the env file
env_path <- system.file("example_data", "env.tsv", package = "microbAIDeR")
env <- read.delim(env_path, header=T, row.names = 1, sep='\t')
# We need to convert the Group column in a factor for subsequent appropriate use of the functions
env$Group = factor(env$Group, levels = c("Group 1", "Group 2"))

# The example data consists of 90 samples equally divided in two groups: "Group 1" and "Group 2"
str(env)
```
```diff
# 'data.frame':	90 obs. of  7 variables:
#     $ Group     : Factor w/ 2 levels "Group 1","Group 2": 1 2 1 1 1 2 2 1 1 1 ...
# $ Param.1   : int  1 1 1 1 1 0 0 1 0 1 ...
# $ Param.2   : int  0 0 0 0 0 1 1 0 1 0 ...
# $ Param.3   : int  0 0 0 0 0 0 0 0 0 0 ...
# $ Param.4   : int  0 0 0 0 1 0 0 0 0 0 ...
# $ Param.5   : int  0 1 0 1 0 0 1 0 1 0 ...
# $ MultiGroup: chr  "Alpha" "Alpha" "Alpha" "Alpha" ...
```

This example dataset includes 90 samples. We first focus on the Group variable, that equally divides the samples in two groups: Group 1 and Group 2.

<br>

***
### Alpha diversity

We can now load the alpha diversity data, output of a 16S run.
The table consists of computed values of diversity for the 90 samples with the Shannon, Observed ASVs, and Faith's PD metrics.

```R
alpha_path <- system.file("example_data", "alpha.tsv", package = "microbAIDeR")
alpha <- read.delim(alpha_path, header=T, sep='\t', row.names = 1)
str(alpha)
```
``` diff
#'data.frame':	90 obs. of  3 variables:
#   $ shannon     : num  2.611 2.511 0.594 2.987 2.995 ...
#   $ observed_asv: int  71 66 4 9 62 47 8 66 15 68 ...
#   $ faith_pd    : num  1.17 1.72 1.55 1.45 1.33 ...
```

The primary function in this package is ```compute_wilcoxon_and_plot()```.  
This function requires a data table with samples in columns and features in rows (in this case, different alpha diversity metrics). Samples must be grouped in a factor to conduct comparative analyses of each feature's distribution between groups (two or more). For each feature, the script computes pairwise Wilcoxon tests comparing the distribution among groups, generating boxplots using ggplot. The computed _p-values_ are adjusted for multiple comparisons using the method of choice (False Discovery Rate by default), and a corrected version of the _p-values_ and boxplots is returned. 
Let's examine an example:

```R
# Create a result folder where to store all the output of the tutorial
# We use the mkdir function of microbAIDeR to create the output folder
mkdir("Results")

# Check that the samples are aligned to the metadata table : in this way we ensure that the grouping variable is aligned to the feature values in alpha
all( rownames(alpha) == rownames(env) )

# The features needs to be in the rows. The samples in the columns
alpha = as.data.frame( t( alpha ))


compute_wilcoxon_and_plot( data = alpha, 
                           group = env$Group, 
                           p.adjust.method = "fdr", 
                           taxlevel = "alpha", save.path = "Results/alpha_diversity",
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
|   |-- alpha_wilcox_fdr.pdf
|   |-- alpha_wilcox_uncorrected.pdf
|   `-- alpha_wilcoxon_pairwise.xlsx
```

The PDF files contain the boxplots, plotted by default in a 4x4 layout on each page. One PDF displays the significance with uncorrected _p-values_, while the other presents the corrected _p-values_, in this case using False Discovery Rate (FDR). The conversion of _p-values_ into symbols is performed by the ```sicFunction()``` function from this package, as follows:

| Symbol | Values |
| --- | --- |
| **** | p < 1e-04 |
| *** | p < 0.001 |
| ** | p < 0.01 |
| * | p < 0.05 |
| ° | p < 0.1 |

Example of the output plots: <br>
<div align=center>
  <img width="656" alt="Alpha diversity boxplots" src="https://github.com/user-attachments/assets/2a4cace4-acff-4176-89cb-05043d57fc74" height="486">
</div>

<br>
The Excel file "alpha_wilcoxon_pairwise.xlsx" comprises a primary sheet detailing the parameters passed to the function, along with four additional sheets delineating pairwise comparisons between groups based on Wilcoxon tests, including both uncorrected and corrected p-values. In the *_clean Excel sheets, blank cells are utilized to denote non-significant p-values, facilitating the readability of tables encompassing numerous comparisons and features.<br>
Here a snapshot of the output excel sheets:

<div align=center>
  <img width="1260" alt="Alpha excel wilcoxon sheet example" src="https://github.com/user-attachments/assets/3e8a3a9b-9bb2-4e40-bd93-af878e256084" height="100">
</div>


<br>

Additional parameters can be passed to the function, so I recommend consulting the _help_ documentation to explore its full potential. For instance, since the function utilizes ggplot2, you can adjust plot margins, text size, and other custom parameters by passing arguments to the function. For example:

```R
compute_wilcoxon_and_plot( data = alpha, 
                           group = env$Group, 
                           p.adjust.method = "bonferroni", 
                           taxlevel = "alpha_custom", save.path = "Results/alpha_diversity",
                           color.grouping = c("navajowhite", "salmon"),
                           text.y.size = 5, text.y.title.size = 7,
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

<div align=center>
  <img width="656" alt="Custom alpha diversity boxplots" src="https://github.com/user-attachments/assets/75597165-ca49-44ad-a54d-ed4d3abb18f9" height="546">
</div>

<br>
<br>
<br>

***
### Plot compositional data

This same function can be used to plot the distribution of the relative abundances of the taxa among the study groups. For example, let's imagine to have a clean filtered OTU table at the genus level:

```R
genera_path <- system.file("example_data", "genera_example.tsv", package = "microbAIDeR")
genera <- read.delim(genera_path, header=T, row.names = 1, sep='\t')
all( colnames(genera) == rownames(env) )

compute_wilcoxon_and_plot( data = genera, 
                           group = env$Group, 
                           p.adjust.method = "fdr", 
                           taxlevel = "L6", save.path = "Results/Compositional",
                           color.grouping = c("navajowhite", "salmon"), plot.not.sig = TRUE )
```
This will create a new folder inside the _Results_ folder, as such:

```diff
|-- Compositional
|   |-- L6_wilcox_fdr.pdf
|   |-- L6_wilcox_uncorrected.pdf
|   `-- L6_wilcoxon_pairwise.xlsx
|-- alpha_diversity
|   |-- alpha_wilcox_fdr.pdf
|   |-- alpha_wilcox_uncorrected.pdf
|   |-- alpha_custom_wilcox_fdr.pdf
|   |-- alpha_custom_bwilcox_uncorrected.pdf
|   |-- alpha_custom_wilcoxon_pairwise.xlsx
|   `-- alpha_wilcoxon_pairwise.xlsx
```
Note that the plots within the PDF file are arranged based on significance. In this scenario, a plot is generated for all genera even if no significant comparisons were detected due to the ```plot.not.sig = TRUE``` argument being specified. <br>
In order to plot in the PDF file only the features showing at least one statistically significant comparison the ```plot.not.sig = TRUE``` argument can be set. <br>
If you want to maintain the order of the features according to the ```rownames()``` of the input ```data``` argument, the parameter ```plot.order``` can be set to "rownames" instead of "kruskal". You are welcom to check the documentation of the function for additional details running ```?compute_wilcoxon_and_plot``` in your R Console.
Furthermore, a more sophisticated representation can be achieved by tuning the input parameters of the function:

```R
compute_wilcoxon_and_plot( data = genera, 
                           group = env$Group, 
                           p.adjust.method = "fdr", 
                           taxlevel = "L6_custom", save.path = "Results/Compositional",
                           color.grouping = c("navajowhite", "salmon"), plot.not.sig = FALSE, #plot.not.sig is FALSE by default
                           nrow.graph = 2, ncol.graph = 3, jitter.pch = 24,
                           additional.params = theme(panel.background = element_blank(), 
                                                     axis.text.x = element_blank(), axis.ticks.x = element_blank(),
                                                     axis.title.y = element_text(size = 5, face = "italic"),
                                                     panel.grid.major = element_line(colour = "grey90", linewidth = 0.28), 
                                                     legend.position = 'right', legend.key.size = unit(0.2, "cm"), 
                                                     legend.text = element_text(size = 5), legend.title = element_blank(), 
                                                     legend.background = element_blank(), legend.box.background = element_blank(),
                                                     panel.grid.minor = element_line(colour = "grey95", linewidth = 0.04) )
)
```
<div align=center>
  <img width="656" alt="Custom genera boxplots" src="https://github.com/user-attachments/assets/02890d7e-9f0c-4ce0-aa40-379e9b72c3ce" height="456">
</div>


<br>
<br>

***
### Two-group associations with Volcano plots

In the case of a two-group study, the ```compute_wilcoxon_and_plot()``` function would generate many tiny 2-boxplot graphs, which might be cumbersome, especially if there are several significant differences. To address this issue, since microbAIDeR 0.2.0, we introduced the function ```compute_volcano_plots()```. This function accepts the same input data as the ```compute_wilcoxon_and_plot()``` function but produces a single volcano plot, illustrating the Log-Fold change of each taxon between the two groups. <br>
The formula used for computing the LFC is the following:

Log-Fold Change (LFC) formula:<br>
```diff
             ( w1 * median(group1) + (1 - w1) * mean(group1) )
LFC = log ( -------------------------------------------------- )
             ( w2 * median(group2) + (1 - w2) * mean(group2) )
```

Where:
* ```group1``` and ```group2``` are the two groups being compared.
* ```w1``` and ```w2``` control the weighting of median and mean for each group:
    - ```w1 = 1``` and ```w2 = 1```: full weight to median.
    - ```w1 = 0``` and ```w2 = 0```: full weight to mean.
    - Intermediate values (e.g., ```w1 = w2 = 0.5```) give equal weight to both. You can adjust ```w1``` and ```w2``` based on data distribution. For example, using a higher weight for the median in zero-inflated or skewed data or add more weight for the mean in normally distributed data.
 
<br>
How to interpret the Log Transformation:

* Positive LFC: group1 has higher values.
* Negative LFC: group2 has higher values.

<br>

Let's look at an example:


```R
compute_volcano_plots(data = genera,
                      group = env$Group,
                      taxlevel = "L6", 
                      save.path = "Results/Compositional")
```
The function produces two output files:<br>

* A PDF file containing four volcano plots. The left plots show uncorrected Wilcoxon _p-values_, while the right ones display _p-values_ adjusted for multiple comparisons using FDR (False Discovery Rate) by default. The first sheet of plots contains volcano with taxa points with diameter proportional to the median relative abundance of the taxa in the group it's leaning towards in the LFC scale. This means, points with ```LFC > 0``` are represented with point size proportional to that taxa relative abundance in Group 1. _Vice versa_ taxa associated to Group 2 (```LFC < 0```) will have point size proportional to their abundance in Group 2. In the second sheed the points are scaled with the same logic, but based on average relative abundance instead of median. The multiple testing correction method can be changed via the ```p.adjust.method``` argument.
* An Excel file containing tables for all taxa, including uncorrected and corrected _p-values_ for the two-group comparison, as well as the average, Standard Error of the Mean (SEM), median and Standard Error of the Median (SEMedian) relative abundance in each group. This output mirrors the one produced by the ```compute_wilcoxon_and_plot()``` function when a two-group factor is supplied.<br>

<br>
As previous functions, additional parameters for ggplot2 plotting can be passed:

```R
compute_volcano_plots(data = genera,  
                      group = env$Group,
                      taxlevel = "L6_custom", 
                      save.path = "Results/Volcano",
                      align.legend = TRUE,arrow.text.cex = 1,label.padding = 3,
                      additional.params = theme(panel.background = element_blank(), 
                                                axis.title.y =  element_text(size = 16),
                                                axis.title.x =  element_text(size = 16),
                                                panel.grid.major = element_line(colour = "grey90", linewidth = 0.28), 
                                                legend.position = 'right', legend.key.size = unit(0.5, "cm"), 
                                                legend.text = element_text(size = 5), 
                                                legend.background = element_blank(), legend.box.background = element_blank(),
                                                panel.grid.minor = element_line(colour = "grey95", linewidth = 0.04)
                                                )
                      )
```

Resulting in:

<div align=center>
  <img width="677" alt="Custom volcano medians" src="https://github.com/user-attachments/assets/8724568c-58bf-443e-97e6-d1e6ceacf605" height="530">
  <img width="677" alt="Custom volcano means" src="https://github.com/user-attachments/assets/5f227dab-e116-4229-a940-696d122a078a" height="530">
</div>

<br>

<br>

***
###  Multiple group testing 

Now let's consider the MultiGroup column of our env file to group our samples into four groups: Alpha, Beta, Gamma, and Delta. While we can still use the ```compute_wilcoxon_and_plot()``` function, the volcano plot may not be suitable (except for two-group comparisons only). Since microbAIDeR 0.2.0, it's possible to specify a list of pairwise levels to select the comparisons to be tested with Wilcoxon tests. Prior to this version, all pairwise comparisons were conducted using the ```pairwise.wilcox.test()``` function, potentially resulting in the plotting of unwanted comparisons and over-correction of p-values. Let's explore how to specify only selected comparisons for the function. Suppose we only want to make these comparisons (for some reason):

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
                           save.path = "Results/Compositional/Multigroup",
                           color.grouping = c("#219ebc", "#4f6f31","#ffb703","#d62828" ),
                           comparison.list = comp_list,
                           additional.params = theme(panel.background = element_blank(), 
                                                     axis.text.x = element_blank(), axis.ticks.x = element_blank(),
                                                     panel.grid.major = element_line(colour = "grey90", linewidth = 0.38), 
                                                     legend.position = 'right', legend.key.size = unit(0.2, "cm"), 
                                                     legend.text = element_text(size = 5), legend.title = element_blank(), 
                                                     legend.background = element_blank(), legend.box.background = element_blank(),
                                                     panel.grid.minor = element_line(colour = "grey95", linewidth = 0.08))
)
```

Here an example of the outputs from the uncorrected P-values PDF file:<br>
<div align=center>
  <img width="677" alt="Multigroup uncorrected boxplot" src="https://github.com/user-attachments/assets/cb698677-c7d6-4483-a6fa-2ed2b9ae1ffc" height="480">
</div>



<br>And in the FDR corrected ones only _Parabacteroides_ results significant, for the Beta-vs-Delta comparison:
<div align=center>
  <img width="300" alt="Multigroup corrected boxplot" src="https://github.com/user-attachments/assets/e5c908f4-56fc-4a34-a6f2-390229d05279" height="220">
</div>


<br>
With a multiple-group analysis, the tabular output of the p-values becomes more and more handy compared to the tidy output table of microbAIDeR version <0.2.0. The uncorrected and fdr sheets report all the pairwise comparison p-values, as well as Mean, Standard Error of the Mean (SEM), Median and Standard Error of the Median (SEMedian) values in each group: <br>

<div align=center>
  <img width="1260" alt="Multigroup fdr pvalues table" src="https://github.com/user-attachments/assets/ab100ae1-a6bb-4ad6-b043-d73400d84c61" height="200">
</div>


For a prompt identification of significant comparisons, the _uncorrected\_clean_ and _fdr_clean_ sheets carry blank cells in correspondence of non-significant p-values. Here a partial screenshot of the _uncorrected\_clean_ :<br>


<div align=center>
  <img width="1260" alt="Multigroup fdr pvalues clean table" src="https://github.com/user-attachments/assets/aa2dd3b7-2ed9-4939-a14a-1ebdb57af1fb" height="200">
</div>


<br><br>
If no comparison list is supplied to the function (or if set to NULL), multiple comparisons are performed among all possible pairwise combinations of the group factor.

```R
compute_wilcoxon_and_plot( data = genera,
                           group = env$MultiGroup,
                           p.adjust.method = "fdr",
                           taxlevel = "L6_Allcomparisons", 
                           save.path = "Results/Compositional/Multigroup",
                           color.grouping = c("#219ebc", "#4f6f31","#ffb703","#d62828" ),
                           #comparison.list = comp_list,
                           additional.params = theme(panel.background = element_blank(), 
                                                     axis.text.x = element_blank(), axis.ticks.x = element_blank(),
                                                     panel.grid.major = element_line(colour = "grey90", linewidth = 0.38), 
                                                     legend.position = 'right', legend.key.size = unit(0.2, "cm"), 
                                                     legend.text = element_text(size = 5), legend.title = element_blank(), 
                                                     legend.background = element_blank(), legend.box.background = element_blank(),
                                                     panel.grid.minor = element_line(colour = "grey95", linewidth = 0.08))
)
```
As you can see from the plot below, the comparison between Gamma and Delta has been computed as well:

<div align=center>
  <img width="300" alt="Multigroup boxplot no comparison example 1" src="https://github.com/user-attachments/assets/1ca05acf-0432-461f-a6ff-eea713a4503c" height="220">
  <img width="300" alt="Multigroup boxplot no comparison example 2" src="https://github.com/user-attachments/assets/89a8e440-79c5-42a0-9627-9d8814e2cdd7" height="220">
</div>



<br>
<br>
Remember that the Wilcoxon tests conducted by default are not paired, thus if you're working with matched pairs or before/after samples, or repeated measures consider setting the paired argument to TRUE after consulting the function's help section. <br>

```R
?compute_wilcoxon_and_plot
```
<br>
<br>

***
### Conduct beta diversity analyses with PCoA plots <br>
In this section, we will utilize the second main function of **microbAIDeR**: ```compute_beta_diversity()```
This function requires as input the distance matrix of beta diversity, which can be computed either by 16S pipelines, such as our [16S-KrakenBracken-Pipeline](https://github.com/FabbriniMarco/16S-KrakenBracken-Pipeline) or by the user. The input can be provided directly by specifying the path to the _beta_diversity_ folder produced by the **16S-KrakenBracken-Pipeline** script with the ```beta.folder.path``` argument or providing single distance matrix files with the ```manual.beta.path``` argument.
Alternatively, you can adapt any of your outputs to match the required format for the automated ```beta.folder.path``` by organizing the beta diversity distance matrix exactly according to the specified hierarchy and file names, as such:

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

The function can accept a beta diversity distance matrix with a higher number of samples than the ones to be considered in the analysis. For this purpose, the ```sample.list``` argument requires a _character_ vector specyfing the sample names that will be used to subset and order each distance matrix provided. <br>
Starting from ```microbAIDeR``` v0.3.0 the function uses ggplot to produce PCoA plots. In this case the MDS is computed using the ```cmdscale()``` built-in function of R. If the ```use.ggplot``` argument is set to ```FALSE```, the function returns the output using only R-base and produces outputs as in ```microbAIDeR < 0.3.0```. In this case, the function computes a MDS with the **capscale** function from the [vegan](https://github.com/vegandevs/vegan) R package. <br>
In both cases, a series of possible PCoA plots in SVG format are produced:

| Argument | Product |
| --- | --- |
| by default | Basic plot only representing each sample as a dot |
| spiders = TRUE | Basic plot with spiders plotted. If ```use.ggplot = FALSE``` the ```ordispider``` function is used |
| ellipses = TRUE | Basic plot with ellipses computed with the ```calc_ellipse()``` function of ```microbAIDeR``` using specified confidence level for the ```qchisq()``` assessment of point distribution. If ```use.ggplot = FALSE```, ellipses are computing using SE method (_kind = "se"_)plotted with the ```ordiellipse``` function at the specified confidence interval |
| ellipse.focus = TRUE | This works only if ```use.ggplot = FALSE```. Produces a basic plot with ellipses as above but with tinier points, to increase the focus on the ellipses (good for dataset with lots of samples) |
| ellipse.fill = TRUE | Basic plot with ellipses with dense color fill. If ```use.ggplot = TRUE``` ellipses are filled by default. In both cases fill density can be controlled via the ```ellipse.alpha``` parameter |

The differences in sample distribution between groups are tested with the [pairwise.adonis()](https://github.com/pmartinezarbizu/pairwiseAdonis) function, providing an excel file with both corrected and uncorrected _p-values_.
In addition, the intra-group beta diversity variance is computed considering the ```lower.tree``` of the beta diversity matrix for each group. Differences in intra-group values are tested and Range, interquartile range (IQR) and variance are plotted in a PDF file. In detail, the function computes the intra-group variance from a beta diversity matrix by considering pairwise distances within each group. It first removes the lower triangle of the distance matrix and calculates the variance for each group, which is visualized in a bar plot. The function also calculates the range and IQR for the pairwise distances, providing additional bar plots for these statistics. A Kruskal-Wallis test is performed to assess whether there are significant differences in variance between groups, and pairwise Wilcoxon tests are used to compare variances between specific group pairs. The results include uncorrected and adjusted p-values, offering a detailed statistical comparison of intra-group variances. This analysis is helpful for evaluating the homogeneity of dispersion across groups in beta diversity studies.

<br>
Let's have a look at an example code:

```R
beta_path <- system.file("example_data", "beta_diversity", package = "microbAIDeR")

compute_beta_diversity(beta.folder.path = beta_path, 
                       save.path = "Results/Betadiv",
                       group = env$Group,
                       sample.list = rownames(env) , 
                       ellipses = TRUE, spiders = TRUE, 
                       svg.width = 5, svg.height = 3, ellipse.lwd = 1.1,
                       spiders.lwd = 1, cex.points = 1.5,
                       color.grouping = c("navajowhite", "salmon"),
                       width.graph = 3, height.graph = 3,
                       additional.params = theme(panel.background = element_blank(), 
                                                 title = element_text(size = 6),
                                                 axis.ticks.x = element_blank(),
                                                 axis.ticks.y = element_line(linewidth = 0.25), 
                                                 axis.ticks.length.y = unit(1, "pt"),
                                                 axis.title.y = element_text(size = 6),
                                                 axis.text.x = element_text(size = 5),
                                                 axis.text.y = element_text(size = 4))
)
```

The produced files are: <br>

``` diff
|-- Betadiv
|   |-- beta_adonis.xlsx
|   |-- beta_variance.xlsx
|   |-- braycurtis_ggplot.svg
|   |-- braycurtis_ggplot_ellipse.svg
|   |-- braycurtis_ggplot_spiders.svg
|   |-- braycurtis_intragroup_variance.pdf
|   |-- jaccard_ggplot.svg
|   |-- jaccard_ggplot_ellipse.svg
|   |-- jaccard_ggplot_spiders.svg
|   |-- jaccard_intragroup_variance.pdf
|   |-- unweighted_unifrac_ggplot.svg
|   |-- unweighted_unifrac_ggplot_ellipse.svg
|   |-- unweighted_unifrac_ggplot_spiders.svg
|   |-- unweighted_unifrac_intragroup_variance.pdf
|   |-- weighted_unifrac_ggplot.svg
|   |-- weighted_unifrac_ggplot_ellipse.svg
|   |-- weighted_unifrac_ggplot_spiders.svg
|   `-- weighted_unifrac_intragroup_variance.pdf

```

It's also possible to produce legacy outputs:
```R
compute_beta_diversity(beta.folder.path = beta_path, 
                       save.path = "Results/Betadiv/Legacy_output",
                       group = env$Group,
                       sample.list = rownames(env) , use.ggplot = FALSE, #Legacy output
                       ellipses = TRUE, ellipse.focus = TRUE, ellipse.fill = TRUE, ellipse.lwd = 2.5, ellipse.alpha = 40,
                       color.grouping = c("navajowhite", "salmon") )
```
Which results in the following files

``` diff
|-- Legacy_output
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
I encourage you to explore all the arguments that can be passed to this function by consulting its documentation and examining all the outputs. The produced plots are useful for an initial exploration of the data, enabling the creation of tailored, publication-grade plots for the desired metric.<br>

```
?compute_beta_diversity()
```

<br>
Here, an example of the plots produced above with the first command for the Weighted UniFrac distance metric:<br>

<div align=center>
  <img width="380" alt="weighted beta classic" src="https://github.com/user-attachments/assets/b142a6f9-1538-4cfb-9be2-3edc808c7369" height="250">
  <img width="380" alt="weighted beta ellipse" src="https://github.com/user-attachments/assets/c8b567ea-a43b-4764-93b4-a0e3db61c13f" height="250">
<img width="380" alt="weighted beta spiders" src="https://github.com/user-attachments/assets/33efb58b-fac9-4812-8ad7-98f70f2b7c58" height="250">
</div>
<br>
<div align=center>
<img width="380" alt="Weighted beta intragroup variance" src="https://github.com/user-attachments/assets/fb5cf3a4-adc0-401a-be67-a8079a45607a" height="390">
</div>

<br>
<br>

***
### Correlation made easy

Another main function of this R-package is ```correlation_custom()```. This function accepts two tables as input, one with feature data (microbiota relative abundances) and one with parameter data (metadata such as biochemical or environmental measures) to be correlated. <br>
Both tables need to carry the sample names in the rownames so that  ``` rownames(feature_data) == rownames(parameter_data) ```. <br>
The function computes correlation coefficients and _p-values_ between all features and all parameters. The parameters can be either continuous values (for which Pearson, Kendall and Spearman correlations can be implemented) or binary values (for which a Point-Biserial correlation will be used).<br>
The coefficient values and uncorrected _p-values_ are filtered according to a specified threshold (default = 0.05), then _p-values_ are corrected with the method passed to the ```p.adjust.method``` argument (default is FDR) and only corrected significant correlations are retained. Lastly, correlations are filtered according to a minimum absolute value of the correlation coefficient (default = 0.3). <br>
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
# List of 7
# $ uncorr_correlation     :'data.frame':	27 obs. of  5 variables:
#     ..$ Param.1: num [1:27] 0.0768 0.1187 -0.0777 0.0699 -0.2604 ...
# ..$ Param.2: num [1:27] 0.078 -0.173 0.247 -0.15 0.12 ...
# ..$ Param.3: num [1:27] -0.111 -0.074 0.181 -0.106 0.268 ...
# ..$ Param.4: num [1:27] 0.2297 0.2521 -0.0268 -0.1521 -0.0425 ...
# ..$ Param.5: num [1:27] -0.0197 0.0404 -0.1713 0.2237 -0.1202 ...
# $ uncorr_pvalues         :'data.frame':	27 obs. of  5 variables:
#     ..$ Param.1: num [1:27] 0.4718 0.2651 0.4669 0.5128 0.0132 ...
# ..$ Param.2: num [1:27] 0.4651 0.1028 0.0188 0.1575 0.2604 ...
# ..$ Param.3: num [1:27] 0.2955 0.488 0.0871 0.3181 0.0106 ...
# ..$ Param.4: num [1:27] 0.0294 0.0165 0.8019 0.1525 0.6909 ...
# ..$ Param.5: num [1:27] 0.854 0.705 0.106 0.034 0.259 ...
# $ corrected_correlation  :'data.frame':	13 obs. of  1 variable:
#     ..$ Param.3: num [1:13] 0.268 0.301 0.316 0.318 0.318 ...
# $ corrected_pvalues      :'data.frame':	13 obs. of  1 variable:
#     ..$ Param.3: num [1:13] 0.02202 0.00976 0.00728 0.00728 0.00728 ...
# $ corr_strong_correlation:'data.frame':	11 obs. of  1 variable:
#     ..$ Param.3: num [1:11] 0.301 0.316 0.318 0.318 0.318 ...
# $ corr_strong_pvalues    :'data.frame':	11 obs. of  1 variable:
#     ..$ Param.3: num [1:11] 0.00976 0.00728 0.00728 0.00728 0.00728 ...
# $ call                   :'data.frame':	4 obs. of  1 variable:
#     ..$ V1: chr [1:4] "Point Biserial correlation" "Uncorrected p-values threshold 0.05" "Multiple comparison p.adjust method fdr" "Corrected p-values threshold 0.05"
# 
```
```R
# We can plot the result with ggcorrplot, for example
#install.packages("ggcorrplot")
library(ggcorrplot)

svglite("Results/corrplot_binary_uncorr_example.svg", width = 10, height = 10)
ggcorrplot( corr = binary_outs$uncorr_correlation , 
            p.mat = as.matrix(binary_outs$uncorr_pvalues), 
            insig="blank", method = "circle",
            outline.color = "seashell3", lab = TRUE, lab_size = 2.1,
            sig.level = 0.05, tl.cex = 10, 
            colors = c("lightgoldenrod2", "#ffffff", "#5171a1") )
graphics.off()

# Test a CONTINUOUS parameter against our continuous feature data
cont_path <- system.file("example_data", "continuous_variables.tsv", package = "microbAIDeR")
cont <- read.delim(cont_path, header=TRUE, row.names=1, sep='\t')

cont_outs <- correlation_custom( feature_data = as.data.frame(t(genera)) ,
                                 parameter_data = cont, 
                                 corr.method = "spearman", p.adjust.method = "bonferroni" )

svglite("Results/corrplot_cont_bonferroni_example.svg", width = 4, height = 4)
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


<div align=center>
<img width="780" alt="Weighted beta intragroup variance" src="https://github.com/user-attachments/assets/97c7791f-8e3b-4ca5-b21b-a52f8551829b" height="260">
</div>

<br>

<div align=center>
<img width="250" alt="Weighted beta intragroup variance" src="https://github.com/user-attachments/assets/180f6133-3ed0-4367-baea-c607bfc2f62f" height="190">
</div>



<br>
<br>

Thank you for following this tutorial!
<br>
For any query feel free to [open an issue](https://github.com/FabbriniMarco/microbAIDeR/issues) or email the developer: fabbrinimarco.mf@gmail.com


***

<br>
<br>
Last edit: 26-09-2024 <br>
Tested on: microbAIDeR v0.3.0