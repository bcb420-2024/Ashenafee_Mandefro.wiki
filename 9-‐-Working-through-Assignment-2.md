# Introduction

This entry will document my progress, workflow, and thought process while working through [Assignment 2](https://q.utoronto.ca/courses/336715/assignments/1208996).

## Objective

To complete an analysis of the trends that are shown in my gene expression dataset [GSE168797](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168797) from Assignment 1.

## Time Commitment

|   Estimated    |   Actual     |
| -------------  | ------------ |
|  400 minutes   |  600 minutes |

# Content

## Getting Started

To start with Assignment 2, I copied over some structural elements from the previous assignment. This includes things like the RMarkdown template (i.e., the properties at the top of the document) and setting up files like the `.bib` and `.csl` files for reference purposes later on.

## Providing Background Information

Since we're doing Assignment 2 assuming that the reader would not have seen Assignment 1, I spent about 1 hour going over some basic concepts that would be touched on more in my report. These concepts include:

- Phytocannabinoids
- Cannabidiol
- SARS-CoV-2

I also provided a short section on the main findings of the paper as well as a copy of the table I used in a previous journal entry to lay out the important bits of the dataset. I've found it great to keep my citations organized from the start and have been using [Zotero](https://www.zotero.org/) with the [Better BibTeX](https://retorque.re/zotero-better-bibtex/) plugin to keep everything in order. The great thing is that I can export my citations to a `.bib` file and keep that `.bib` file continuously updated based on the contents of my Zotero collection.

## Configuring Linters

I wanted to configure the linters for my environment - especially since I kept getting highlights for having my indents at 4 spaces instead of 2 (I prefer 4). I followed [this](https://lintr.r-lib.org/articles/lintr.html#configuring-linters) guide to set up my `.lintr` file and then I was good to go.

## Continuing from Assignment 1

Since Assignment 2 is a continuation of the work done in Assignment 1, the first portion I completed was offering some background on the work done in the previous assignment. I discussed some of the key results from data cleaning (i.e., the number of genes before and after cleaning) and reasoning behind data normalization (including the plots from Assignment 1 to visualize the normalized results).

Additionally, since I did not include an MDS plot in Assignment 1, I included one this time around to help inform how I would proceed with my differential expression analysis and the main parts of Assignment 2. I created two MDS plots - one to show how the samples clustered by treatment, and another to show their clustering by infection-status.

## Differential Expression Analysis

Assignment 2 required creation of a dispersion plot and a mean-variance plot, both of which were straightforward to produce given the instructions from the lecture material. Initially I faced difficulty with my dispersion plot, where I had a sparse amount of data points on the plot. However, I noticed that I was plotting the wrong data only after rewatching the lecture material and discussing with friends.

### Highlighting Genes of Interest

This step was a stressful one because I couldn't find my genes of interest in the cleaned dataset initially, which made me worry that I did something wrong in the data cleaning process. However, I used the HGNC and Ensembl to see what other synonyms exist for the gene symbols I was initially querying with and luckily some of the synonyms showed up in my cleaned data.

For example, `PERK` was a symbol I was searching for in the data but couldn't find. I looked for it on the HGNC website, but couldn't find any working synonyms, with the results only showing me `PERK` and `PEK`. In a last ditch effort, I searched for the gene on the Ensembl website and found that it has `EIF2AK3` as a synonym (which also links to the HGNC website, weirdly enough). I searched for `EIF2AK3` in my cleaned data and found that it was there, which was a huge relief.

### Plot Construction

A lot of my code when creating the plots was pretty similar, and so I believe that the steps I take to construct those plots can be abstracted to a function which can be called repeatedly rather than reusing the same snippet of code over and over again. For example, I can configure a snippet like below:
```r
# Define the genes of interest
genes_of_interest <- c("ERN1", "EIF2AK3", "ATF6")

# Create a data frame of the results
results <- data.frame(
    Gene = rownames(top_cbd_healthy_vs_veh_healthy$table),
    logFC = top_cbd_healthy_vs_veh_healthy$table$logFC,
    PValue = top_cbd_healthy_vs_veh_healthy$table$PValue,
    FDR = top_cbd_healthy_vs_veh_healthy$table$FDR,
    Significant = ifelse(
        (top_cbd_healthy_vs_veh_healthy$table$FDR < 0.05) & abs(top_cbd_healthy_vs_veh_healthy$table$logFC) > 1,
        "Significant",
        "Not Significant"
    ),
    Interest = ifelse(
        rownames(top_cbd_healthy_vs_veh_healthy$table) %in% genes_of_interest,
        "Of Interest",
        "Not of Interest"
    ),
    Regulation = ifelse(
        (top_cbd_healthy_vs_veh_healthy$table$logFC > 1) & (top_cbd_healthy_vs_veh_healthy$table$FDR < 0.05),
        "Upregulated",
        ifelse(
            (top_cbd_healthy_vs_veh_healthy$table$logFC < -1) & (top_cbd_healthy_vs_veh_healthy$table$FDR < 0.05),
            "Downregulated",
            "Not Significant"
        )
    )
)

# Plot the volcano plot
ggplot2::ggplot(
    results,
    ggplot2::aes(x = logFC, y = -log10(FDR), color = Regulation, shape = Interest)
) +
    ggplot2::geom_point(alpha = 0.5) +
    ggplot2::geom_point(data = subset(results, Interest == "Of Interest"),
                        ggplot2::aes(fill = Gene), alpha = 1.0, pch = 21) +
    ggplot2::geom_hline(yintercept = -log10(0.05), linetype = "dashed") +
    ggplot2::geom_vline(xintercept = c(-1, 1), linetype = "dashed") +
    ggplot2::labs(
        title = "Expression in CBD-treated vs DMSO-treated Healthy A549 Cells",
        x = "Log2 Fold Change",
        y = "-log10 FDR",
        color = "Significance",
        fill = "Gene",
        shape = "Gene of Interest"
    ) +
    ggplot2::scale_color_manual(values = c("Upregulated" = "red", "Downregulated" = "hotpink", "Not Significant" = "grey")) +
    ggplot2::scale_fill_manual(values = c("ERN1" = "purple", "EIF2AK3" = "cyan", "ATF6" = "green")) +
    ggplot2::scale_shape_manual(values = c(16, 17)) +
    ggplot2::theme_minimal()
```
To be refactored to a function that takes in arguments like the genes of interest, plot title, and top hits data. This could have been repeated everytime I created a volcano plot, and will be something I consider in my future pipelines/scripts.

## Over-representation Analysis

This was my first time using the g:Profiler R package because in previous excercises, I only used the web tool. However, I used the guide linked in our course modules to get acquainted with the package and was able to produce the results I needed. It wasn't too different from the flow of using the web app which made the learning curve a lot more manageable.

## Supporting my Results

Unfortunately because I'd spent a lot of my time trying to figure out which data was correct (and sometimes even restarting my pipelines), I was unable to have my ORA results match the findings of the paper entirely. Some of the annotations that came up had almost nothing to do with the findings of the paper which had me confused. However, I believe that I did carry out the analysis correctly and there must've been either an issue with the algorithms I used for my data, or the fitting I had done.

I guess one bad omen from assignment 1 was that the data I was working with showed almost no change pre- and post-normalization, hinting that what was uploaded as "raw" probably was already normalized...

# Conclusions

I was able to complete the main parts of the assignment, but I did spend lots of time on parts that, looking back, feel quite trivial. For example, I spent a couple of hours trying to figure out what methods were used by the authors (a lot of this was spent scouring the supplementary materials), but in the end, continued with what I had after consulting with the professor during office hours.

I learned a lesson in my time management, but also this experience tells me that I need to dive further into the mathematical background/reasoning behind some choices we make when using these pipelines (i.e., constructing the design matrix for the DE analysis). I think that if I had a better understanding of these things, I would've been able to troubleshoot my issues more effectively.

# What's Next?

- [ ] Nothing yet...

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).