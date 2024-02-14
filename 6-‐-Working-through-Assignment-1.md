
# Introduction

My progress documented here is a follow-up on my previous entry where I selected a dataset for Assignment 1. You can view that entry [[here | 5 ‐ Searching for and selecting a dataset]]. The main discussion in this entry is about my process in cleaning, pre-processing, and normalizing the dataset I chose.

## Objective

To have successfully cleaned, pre-processed, normalized, and visualized my dataset on the effects of cannabidiol (CBD) in the context of lung cells and SARS-CoV-2.

## Time Commitment

|   Estimated   |   Actual   |
| ------------- | ---------- |
|   10 hours  | 16 hours |

# Content

## Watching the Lectures

Similar to the previous entry, I had to watch the lectures to get acquainted with what I'd have to do for this assignment. This is especially crucial this time around because the world of RNASeq data is new to me, so learning the proper techniques would help set me up for a smooth time through this project. However, as I went through the lecture videos on normalization, I found them frustrating to get through because the audio is a bit muffled.. I feel like trying to understand what's said is taking me a lot more time than I thought but we'll see how long this all takes (hopefully quick).

Due to the audio issues, I decided to dive into the content instead and use the lectures as a guide here and there, with most of my referring coming from the lecture slides. Luckily, I found that as I was working through the assignment, I could get through the lecture a bit easier because I had a better understanding of the content (despite not being able to hear it as well).

## Brief Primer to my Dataset

For this assignment (and the remainder of this course), I chose to use the [GSE168797](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168797) dataset available through the NCBI's [Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/) database. The dataset is associated with [this](https://www.science.org/doi/10.1126/sciadv.abi6110) study.

| Attribute    | Value |
|--------|-------|
| Title  | Cannabidiol Inhibits SARS-CoV-2 Replication through Induction of the Host ER Stress and Innate Immune Responses   |
| Organism | Homo sapiens |
| Paper  | Nguyen, L. C., Yang, D., Nicolaescu, V., Best, T. J., Gula, H., Saxena, D., Gabbard, J. D., Chen, S. N., Ohtsuki, T., Friesen, J. B., Drayman, N., Mohamed, A., Dann, C., Silva, D., Robinson-Mailman, L., Valdespino, A., Stock, L., Suárez, E., Jones, K. A., Azizi, S. A., … Rosner, M. R. (2022). Cannabidiol inhibits SARS-CoV-2 replication through induction of the host ER stress and innate immune responses. Science advances, 8(8), eabi6110. https://doi.org/10.1126/sciadv.abi6110   |
| Samples | 24 |
| Status | Public on Jan 20, 2022   |

My choice was primarily motivated by my fascination with the cannabis plant, especially given how long it's been weaved into human culture and how much potential it has for medical and recreational use (I had a very similar motivation behind choosing my [CSB471](https://csb.utoronto.ca/undergraduate-course/csb471h1/) final project topic). Furthermore, I already had a surface level understanding of the therapeutic potential of cannabidiol (CBD), but it was wild for me to see it being examined for its effects vs. SARS-CoV-2. Especially given the favourable outcome of the paper - it's crazy to think that something we dealt with for over 2 years (at least pandemic-era) *could* have been mitigated by a constituent of cannabis!

## Assignment 1 - Workflow

The overall pipeline with my approach to the assignment was:

1. **Package Installation**: Nothing too fancy here, just installing the necessary packages as the rest of the downstream pipeline depended on them.
2. **Data Access**: I had to access the dataset from the GEO database and download it.
3. **Fetching Background Information**: This involved understanding the dataset's structure and the metadata associated with it.
4. **Data Pre-Processing**: This involved cleaning the dataset and preparing it for normalization. This step contained multiple sub-steps that are discussed below.
5. **Data Normalization**: This involved normalizing the dataset to ensure that the data was comparable across samples.
6. **Data Visualization**: This involved visualizing the dataset to get a better understanding of the data and to see if there were any patterns or trends.

### Package Installation

I had to install the following packages to get started:
- `BiocManager`: Used to install Bioconductor packages (i.e., `GEOquery` and `biomaRt`).
- `GEOquery`: Used to access the GEO database and download the dataset.
- `biomaRt`: Used to access the Ensembl database and fetch gene annotations/help map gene IDs.
- `knitr`: Used to generate reports in R.

### Data Access

I had to access the dataset from the GEO database and download it. This was pretty straightforward given that I could use the `GEOquery` package in R to fetch the data I needed.

### Fetching Background Information

This step was pretty intuitive to me since I had worked a lot with Ensembl (and GenBank) for my BCB330 project. Although that was in Python, the concepts were similar and the knowhow of navigating Ensembl's database came in handy. I used the `biomaRt` package to access the Ensembl database and fetch gene annotations to help map gene IDs.

### Data Pre-Processing

This was the most time-consuming part of the assignment. It involved cleaning the dataset and preparing it for normalization. I found myself constantly needing to look back at the lecture notes and slides to ensure I was hitting every point in terms of cleaning. Even after I had "finished" my assignment/pipeline, I kept coming back to this stage to see if there was something I had missed (since my visualizations look very similar before and after normalization - more on this later).

Overall, to accomplish this step I ended up doing the following:
- Mapping gene IDs to gene symbols.
- Removing rows/entries without any gene symbols (i.e., `NA`).
- Removing rows/entries with empty gene symbols (i.e., `""`).
- Removing rows/entries with a 0 count value for all experimental conditions.
- Flattening duplicate entries (i.e., multiple entries for the same gene symbol).
    - This was done by summing along the columns for each gene symbol so that there was only one entry (in each condition) per gene symbol based off the sum of all the duplicates.
- Removing rows/entries with a low cpm (counts per million) value.
    - This was done by removing rows/entries with a cpm value less than 1 in at least 6 of the samples. 6 was chosen because there were 6 samples in each of my conditions of interest (i.e., 6 samples for the mock (no infection) and 6 samples for the SARS-CoV-2 infection).

### Data Visualization & Normalization

As part of the requirements, I created both a box plot and a density plot of my dataset (which was now thoroughly cleaned) before and after normalization. However, this step led me to realize that the dataset I had been working with was likely normalized from the start! I came to this conclusion because there were no discernible differences between the box and density plots before and after normalization. In this context, I think of 'discernible' as the difference we saw in the lecture slides/example given before and after normalization where there were clear changes.

As a result of this discovery, since I found out close to submission time, I ended up trying to discuss this in my report and I also included the code I would have used to normalize the dataset (had it not been normalized already). The pivot route I feel I could take here is explaining that my code could help 'verify' whether the dataset is indeed normalized (which it looks to have been). Regardless, both states were visualized using code based on the lecture content. I also re-formatted some labels/added colour codes in my work to make it more presentable.

# Conclusions

I'm glad I was able to get through this assignment, but I'm a bit disappointed that I didn't get to normalize my dataset. I definitely could have spent more time and care with understanding the dataset and its structure before diving into the cleaning and pre-processing steps. However, I also struggle to think of ways I could have avoided this prior to the analysis - especially since the paper mentions that raw data is available through GEO (which is what I used). Overall, I think this is a (yet another) good lesson for me to learn in terms of my time management but also scientific literacy - with a large emphasis on materials/methods since I often shy away from those sections.

# What's Next?

- [ ] Catch up with this week's lectures.

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).