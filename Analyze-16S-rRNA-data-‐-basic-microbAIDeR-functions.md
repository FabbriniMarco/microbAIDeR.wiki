Welcome to the microbAIDeR wiki!  
For the purpose of this tutorial, we presume that this R-package and its dependancies have already been installed followind the [README.md](https://github.com/FabbriniMarco/microbAIDeR#readme) instructions.  

You will find a set of example input files in the "example data" folder of this repository.  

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
```

This example dataset includes 90 samples, equally divided between two groups: "Group 1" and "Group 2"


### Alpha diversity

We can now load the alpha diversity data, output of a QIIME2's run.  
The table consists of computed values of diversity for the 90 samples with the Shannon, Observed ASVs and Faith's PD metrics.  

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

The first main function from this package is _compute_wilcoxon_and_plot_.  
This function requires as input a data table with samples on the columns and features on the rown (in this case the different alpha diversity metrics). Samples needs to be grouped in a certain way in order to conduct comparative analyses of each feature's distribution between the groups (two or more). For each feature, the scripts computes the pairwise Wilcoxon tests comparing the distribution of that feature between the groups, producing boxplots with ggplot. The compute _p-values_ are adjusted for multiple comparisons with the method of choice (False Discovery Rate by default) and a correct version of the _p-values_ and boxplots is returned as well.  
Let's have a look at an example:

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
|**data** | the numeric _data.frame_ with the alpha diversity values, metrics on the rows, samples in the columns.
| **group** | the _factor_ with the grouping for the samples in alpha.
| **taxlevel** | this is a prefix for the name of the output files. Feel free to choose the one best representing the data you are passing to the function.
| **save.path** |the path where to save the outputs. If the folder does not exist, it will be created.
| **color.grouping** | The colors for each group in the boxplots. You need to provide ass many colors as the number of levels in the grouping factor. Colors will be assigned to the group in the same order in which they appear on the factor's levels.  
  
<br>
<br>
The command above will produce the output folder with two PDF files and an Excel file, as such:

``` diff
|-- alpha_diversity
|   |-- alpha_boxplot_wilcox_fdr.pdf
|   |-- alpha_boxplot_wilcox_uncorrected.pdf
|   `-- alpha_wilcoxon_pairwise.xlsx
```

The PDF files contain the boxplots, plotted by default in a 4x4 fashion in each PDF page, one with uncorrected pvalues significance, and one corrected with FDR. The _p-values_ conversion into symbols is operated by the _sicFunc()_ function from this package, as such:

| Symbol | Values |
| --- | --- |
| **** | p < 1e-04 |
| *** | p < 0.001 |
| ** | p < 0.01 |
| * | p < 0.05 |
| ° | p < 0.01 |

Example of the output plots: <br>
<img width="763" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/1b01b6cc-7766-45ab-a5d4-e055f6c4138f">

<br>
The excel file "alpha_wilcoxon_pairwise.xlsx" contains a first sheet reporting the parameter passed to the function, and two additional sheet reporting the pairwise comparisons between groups according to Wilcoxon tests, for both multiple comparisons corrected and uncorrected values.
<br>

Additional parameters can be passed to the function, thus I suggest to consult the _help_ to uncover it's full potential. Just to make an additional example, considered that the function exploits ggplot2, the plot margins, text size and custom additional params can be adjusted passing arguments to the function. For example:

```R
compute_wilcoxon_and_plot( data = alpha, 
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
Which gives the following plots:

<img width="520" alt="image" src="https://github.com/FabbriniMarco/microbAIDeR/assets/83694005/342e7335-c9dd-4c7e-be75-46700ff8b8f8">

<br>
<br>
<br>

### Plot compositional data

This same function can be used to plot the distribution of the relative abundances of the taxa in the study groups.
```R
genera <- read.delim("genera_example.tsv", header=T, row.names = 1, sep='\t')
all( colnames(genera) == rownames(env) )

compute_wilcoxon_and_plot( data = genera, 
                           group = env$Group, 
                           p.adjust.method = "fdr", 
                           taxlevel = "L6", save.path = "./Results/Compositional",
                           color.grouping = c("navajowhite", "salmon"), plot.not.sig = TRUE )
```
This will create a new folder inside the _Results_ folder:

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
Note that the plots inside the PDF file are ordered according to significance. In this case a plot is produced for all the genera even if no significant comparison were detected because the ```plot.not.sig = TRUE``` argument was specified. Again a more fancy representation can be achieved tuning the input parameter to the function:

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


***
### Conduct beta diversity analyses with PCoA plots


