# Introduction

This entry discusses my progress for selecting a dataset to be used for the rest of this course. I mention the reasoning behind the field I'm curious to explore (cannabis) and how it informed my dataset choice, as well as how I found the specific dataset I chose. I also include basic information on the dataset to have it easily accessible.

## Objective

To find a dataset that I'm interested in to pursue in terms of analysis for the remainder of this course.

## Time Commitment

|   Estimated   |   Actual   |
| ------------- | ---------- |
|   30 minutes  | 80 minutes |

# Content

## Watching the Lectures

I started by watching both videos uploaded under Week 3 which I initially thought I wasn't going to do. The reason I changed my mind is because I had a fair amount of time I didn't want to spend working on my BCB430 project (I've hit roadblocks - lots of them 🥲) and figured I wouldn't want to miss any nuances or important info on the process of finding a dataset for this course.

This partially stems from my experience in BCB410 where I had a direct conflict and had to miss the lectures - something which came to bite me later on! Now as much as I can, I'm trying to keep up with lectures.

The first video was useful but because I was watching it late, I didn't retain too much. However, the second video went a lot better since I watched it during the day and was able to follow along in searching for my dataset with the tips given in the video.

## Ideas for a Dataset

As suggested by Professor Isserlin, I used the NCBI's [Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/) database to search for my dataset. Some initial candidate topics I wanted to briefly explore were:

---

### 1. Zebrafish

My BCB430 project is in Professor Qian Lin's lab, and since our lab's primary organism is zebrafish, I thought it couldn't hurt to immerse myself more on the biology of the topic (since I do more tool-development there). However, I didn't explore this option further *after* watching the second lecture video since we should focus on human datasets.

### 2. Cannabis

I feel like there's so much potential with cannabis that we have yet to tap into (beyond recreational use, but even then, imagine being able to target the high to be more specific to the user's needs!) and I wanted to see if there were any datasets on it. To my surprise, there were a fair amount, and it caught me off guard because in a previous course I'd taken ([CSB471](https://csb.utoronto.ca/undergraduate-course/csb471h1/)), I was having a difficult time finding research in cannabis (however, this was on the recreational side) and so I assumed the landscape of research was barren. Luckily I was proven wrong!

---

I decided to go with the cannabis dataset because it's something I would love to research more (especially in terms of its effects on the human body via gene expression changes) given how versatile the plant is and how widespread its become in our society.

## Finding the Dataset

I went to the GEO database and searched for "cannabis" to start my search. At first I only used the "Top Organisms" filter on the right which let me select "Homo sapiens" (which I figured would let me view results pertaining to humans, similiar to other NCBI services like GenBank). I quickly realized that it wouldn't be effective to browse through the 1355 results.

This is where I begun to follow along with the second lecture provided along with Week 3 and so I restarted my queries. In line with the video, I did the following to narrow down my search:

1. Select "Homo sapiens" under the **Organism** filter on the left.
2. Select "Expression profiling by high throughput sequencing" under the **Study type** filter on the left.
3. Select "Customize ..." under the **Supplementary file** filter on the left.
4. Add "TXT" as a filter and click "Show".
5. Select the newly added "TXT" filter under **Supplementary file**.

Initially I had included the **Sample count** filter, but since there were 12 results at this point, I figured I could see which ones are first interesting to me, and then see if the sample count adheres. I could have included the filter to skip this phase.

## The Selected Dataset

I chose [GSE168797](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168797) as my dataset to proceed with after my queries. The dataset is associated with [this](https://www.science.org/doi/10.1126/sciadv.abi6110) study and the main constituent of cannabis examined is cannabidiol (CBD) as opposed to the psychoactive ingredient (i.e., the one that gets you "high"), tetrahydrocannabinol (THC). More information on it is below:

| Attribute    | Value |
|--------|-------|
| Title  | Cannabidiol Inhibits SARS-CoV-2 Replication through Induction of the Host ER Stress and Innate Immune Responses   |
| Organism | Homo sapiens |
| Paper  | Nguyen, L. C., Yang, D., Nicolaescu, V., Best, T. J., Gula, H., Saxena, D., Gabbard, J. D., Chen, S. N., Ohtsuki, T., Friesen, J. B., Drayman, N., Mohamed, A., Dann, C., Silva, D., Robinson-Mailman, L., Valdespino, A., Stock, L., Suárez, E., Jones, K. A., Azizi, S. A., … Rosner, M. R. (2022). Cannabidiol inhibits SARS-CoV-2 replication through induction of the host ER stress and innate immune responses. Science advances, 8(8), eabi6110. https://doi.org/10.1126/sciadv.abi6110   |
| Samples | 24 |
| Status | Public on Jan 20, 2022   |

The dataset contains two supplementary files:

| Filename | Format |
| --- | --- |
| [GSE168797_CBDV_raw_counts.txt.gz](https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE168797&format=file&file=GSE168797%5FCBDV%5Fraw%5Fcounts%2Etxt%2Egz)	| TXT |
| [GSE168797_Raw_gene_counts_matrix.txt.gz](https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE168797&format=file&file=GSE168797%5FRaw%5Fgene%5Fcounts%5Fmatrix%2Etxt%2Egz) | TXT |

# Conclusions

Overall, it was pretty useful to learn how to access data using the GEO database and I think it'll be an indispensible skill as someone in bioinformatics (both now and for the future)! I'm excited to proceed with the dataset and hopefully it'll inspire me to do some exploratory work in my own time on cannabis, with a focus on THC instead of CBD.

# What's Next?

- [x] Look into the requirements of Assignment 1 to see if the dataset adheres to it (while waiting for feedback).
- [x] Potentially list substitute datasets in case the current one doesn't work out.

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).