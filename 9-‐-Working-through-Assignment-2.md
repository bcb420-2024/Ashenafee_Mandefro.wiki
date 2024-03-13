# Introduction

This entry will document my progress, workflow, and thought process while working through [Assignment 2](https://q.utoronto.ca/courses/336715/assignments/1208996).

## Objective

To complete an analysis of the trends that are shown in my gene expression dataset [GSE168797](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168797) from Assignment 1.

## Time Commitment

|   Estimated    |   Actual    |
| -------------  | ----------- |
|  400 minutes   |     minutes |

# Content

## Getting Started

To start with Assignment 2, I copied over some structural elements from the previous assignment. This includes things like the RMarkdown template (i.e., the properties at the top of the document) and setting up files like the `.bib` and `.csl` files for reference purposes later on.

## Providing Background Information

Since we're doing Assignment 2 assuming the reader would not have seen Assignment 1, I spent about 1 hour going over some basic concepts that would be touched on more in my report. These concepts include:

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

# Conclusions


# What's Next?

- [ ] Nothing yet...

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).