# Introduction

This entry corresponds to my submission for the fourth [journal homework assignment](https://q.utoronto.ca/courses/336715/assignments/1209000) which required use of G:Profiler.

## Objective

## Time Commitment

|   Estimated   |   Actual   |
| ------------- | ---------- |
|  50 minutes  |  |

# Content

## Methods

1. I first went to the [G:Profiler](https://biit.cs.ut.ee/gprofiler/gost) website.
2. I accessed the gene list from the assignment instructions.
    - Initially I had downloaded the `.txt` locally.
    - I noticed that G:Profiler has an input box to paste gene names into which led me to access the [RAW file on GitHub](https://raw.githubusercontent.com/bcb420-2020/Student_Wiki/master/genelist.txt) (i.e., I could copy/paste easily).
3. I pasted the gene list into the input box on G:Profiler.
4. Based on the assignment instructions, I modified some options for the analysis:
    - Under "Advanced options", there is an option for *Significance threshold* which corresponds to multiple hypothesis testing. I selected **Benjamini-Hochberg FDR**.
        - I figured out this was the option to change by hovering over the "?" tooltip which stated "Allows to choose method for multiple testing correction".
    - Under "Data sources", I clicked the "clear all" button to uncheck the default options and then checked the following:
        - **GO biological process**
        - **Reactome**
        - **KEGG**

## Curating Results

Some of the results had multiple identifiers show up, so I went through each of them and selected based on:
- Which identifier(s) have the gene name vs. an unannotated title vs. some other gene name?
- Which identifer has the most GO annotations?

For example, for **HLA-DQA1**, the identifiers that were returned included one for HLA-DQA2. This is where I employed my first condition to select the identifier that had the correct gene name.

My results were as follows:

| Gene Symbol | Identifier Selected | GO Annotations |
| ----------- | ------------------- | -------------- |
| NCF1B       | ENSG00000182487     | 0              |
| FOXP3       | ENSG00000049768     | 510            |
| HLA-DQA1    | ENSG00000196735     | 136            |
| CSF2RA      | ENSG00000198223     | 53             |
| P2RY8       | ENSG00000182162     | 48             |
| NAPSB       | ENSG00000131401     | 0              |
| ADAM6       | ENSG00000290844     | 0              |
| SIGLEC5     | ENSG00000268500     | 40             |
| CSAG3       | ENSG00000268916     | 7              | 

After selecting the correct identifier for the ambiguous symbols, I reran the query.

## Inquiry

#### 1. What is the top term returned in each data source?

#### 2. How many genes are in each of the above genesets returned?

#### 3. How many genes from our query are found in the above genesets?

#### 4. Can changing the g:profiler settings to limit the size of the returned genesets between 5 and 200 genes affect the results?

#### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

#### 6. Is TFEC (ENSG00000105967) annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?


# Conclusions

# What's Next?

- [ ] Work on Assignment 2.

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).