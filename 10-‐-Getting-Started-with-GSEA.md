# Introduction

This journal entry will discuss my first exposure to performing a gene-set enrichment analysis (GSEA).

## Objective

Complete the [5th journal-associated homework assignment](https://q.utoronto.ca/courses/336715/assignments/1209001) and learn how to interpret GSEA results.

## Time Commitment

|   Estimated    |   Actual    |
| -------------- | ----------- |
|  120 minutes   | 160 minutes |

# Content

To start, I went to the manual provided with the course notes on how to "[Run GSEA from within R](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html)".

## Getting GSEA

When going to download the `.jar` for running GSEA, I created an account using my UofT credentials since this is an academic endeavour. After creating an account, I went to the [Downloads](https://www.gsea-msigdb.org/gsea/downloads.jsp) tab and chose to download the "GSEA v4.3.3 for the command line (all platforms)" version for use in an R script.

Similar to how the instructions have their setup, I created a directory in my course work folder for the GSEA CLI and placed the `gsea-cli.sh` file in that folder. However, I'm not entirely sure how this should work since all I've got available for my system  (macOS) is a `.app` which is essentially a folder, not an executable like a `.jar`.

## Writing the Script

After setting up the executables I would need, I created a new `.R` file in my "Homework 5" folder which would house all the code I needed to perform this analysis. Initially, the code consisted of the same code provided on the guide. However, I added my own comments after understanding (or at least, thinking I understood) the code to make it more of a learning opportunity.

Eventually, I decided to create an RMarkdown document because I wanted to document my thought process and workflow as I went through this homework piece and learned how to use GSEA. You can access the RMarkdown code [here](https://github.com/bcb420-2024/Ashenafee_Mandefro/blob/main/Homework%205/GSEA.Rmd).

## Errors

Once I'd completed setting up my script for running GSEA, I ran into the following error:

```
openjdk version "11.0.20.1" 2023-08-24
OpenJDK Runtime Environment (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04)
OpenJDK 64-Bit Server VM (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04, mixed mode)
Error: could not open `/home/rstudio/projects/Homework_5/GSEA/gsea.args'
```

I'm not entirely sure what the issue is and it's a bit stressful to debug considering the deadline is soon and the immediate thought is completing my exploration of GSEA on time.

To try and get past this, my approach was to download the recommended image which has the GSEA application available. However, my laptop ran out of storage mid-pull (256 GB is off the table next time I buy a device)... This caused the pull to fail towards the end and I spent some time deleting a copious amount of `node_modules` folders in my development folder to free up space and clone the image for use.

After trying to install the R extension in VS Code for this container, it kept on hanging so I gave up in the interest of time and went back to trying to hash out my problems with GSEA.

## Solution

It turns out I misread the instructions in the GSEA guide and did not include the entire `GSEA_4.3.3` folder in my working environment which prevented the shell script from accessing the `.jar`. This makes a lot of sense and I'm not sure why I overlooked it because earlier I was wondering how the shell script even finds the `.jar` if all I needed was it.

However, after figuring out the command I needed to run, I was worried because I had WARNING messages showing up in my Docker instance. Out of fear, I prematurely stopped the analysis since there was no indication it was still working, and took the command and ran it in my local terminal. The command I ran was:

```sh
./GSEA_4.3.3/gsea-cli.sh GSEAPreRanked -gmx ./generated_data/gsea/Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt -rnk ./data/MesenvsImmuno_RNASeq_ranks.rnk -collapse false -nperm 1000 -scoring_scheme weighted -rpt_label  Mesen_vs_Immuno   -plot_top_x 20 -rnd_seed 12345  -set_max 200  -set_min 15 -zip_report false   -out ./generated_data/gsea  > gsea_output.txt
```

Which is the default command given in the initial guide to GSEA. After I get output from this and the command finishes executing, I will modify the parameters to adhere to the specifications of this homework set.

## Results

After having more patience, my initial GSEA run finished and I did it again but with the instructions given in the 
homework. This means I limited the gene set size to be between 15 and 200, inclusive. I also ensured to make this a gene set permutation type of analysis.

```sh
./GSEA_4.3.3/gsea-cli.sh GSEAPreRanked -gmx ./generated_data/gsea/Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt -rnk ./data/MesenvsImmuno_RNASeq_ranks.rnk -collapse false -nperm 1000 -scoring_scheme weighted -rpt_label  Mesen_vs_Immuno -plot_top_x 20 -rnd_seed 12345  -set_max 200  -set_min 15 -zip_report false   -out ./generated_data/gsea > GSEA_Out_Homework_2.txt
```

Given that the time crunch is really on, I didn't notice that the command is the exact same when I set the parameters as was indicated by the homework instructions. Sadly, I prematurely deleted the results of my first run earlier to 'clean up' for the homework results, but didn't know they'd be the same thing, leading to me running the same analysis again. I'm extremely thankful for the results being accessible via a webpage output as I do not think I would have been able to create parsers for raw data under a time crunch.

## Insights

### General

**1. Explain the reasons for using each of the above parameters.**

- `set_max` and `set_min` are used to limit the gene set size to be between 15 and 200, inclusive. This is done to ensure that the gene sets are not too large or too small, which could lead to false positives or negatives.
    - `set_max` is used to set the maximum gene set size. Modifying this to 200 will help reduce the time that the analysis takes (because there's less to analyze) as it is more stringent than the default of 500. Furthermore it ensures the terms are not too broad.
    - `set_min` is used to set the minimum gene set size. Similar to `set_max`, setting this to 15 means we exclude a number of results (thus taking less analysis time). This acts to ensure the terms we are looking at are not too specific/narrow.

**2. What is the top gene set returned for the Mesenchymal subtype?**

**Gene Set**: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

- 3063 / 5416 gene sets are upregulated in this subtype
- 1518 gene sets are significant at FDR < 25%
- 825 gene sets are significantly enriched at nominal pvalue < 1%
- 1182 gene sets are significantly enriched at nominal pvalue < 5%

**3. What is the top gene set returned for the Immunoreactive subtype?**

- **Gene Set**: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE

- 2353 / 5416 gene sets are upregulated in this subtype
- 1347 gene sets are significantly enriched at FDR < 25%
- 733 gene sets are significantly enriched at nominal pvalue < 1%
- 1071 gene sets are significantly enriched at nominal pvalue < 5%

### Mesenchymal Subtype

**1. What is its pvalue, ES, NES and FDR associated with it.**

- **P-Value**: 0.0
- **ES**: 0.8635254
- **NES**: 2.5444539
- **FDR**: 0.0

**2. How many genes in its leading edge?**

There are **146** genes in the leading edge of the gene set.

**3. What is the top gene associated with this geneset.**

| Gene | Rank |
| ---- | ---- |
| FBN1 | 4    |

### Immunoreactive Subtype

**1. What is its pvalue, ES, NES and FDR associated with it.**

- **P-Value**: 0.0
- **ES**: -0.85694104
- **NES**: -2.8643172
- **FDR**: 0.0

**2. How many genes in its leading edge?**

There are **79** genes in the leading edge of the gene set.

**3. What is the top gene associated with this geneset.**

| Gene | Rank |
| ---- | ---- |
| PROCR | 1960 |

# Conclusions

I must get to doing things on time because I lost a lot of the learning potential by rushing to get things done. However, I do believe I can revisit this for future assignments in this course.

# What's Next?

- [x] [[Work on Assignment 3. | 11 ‐ Working through Assignment 3]]


# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).