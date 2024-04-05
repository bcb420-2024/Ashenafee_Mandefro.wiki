# Introduction

This entry corresponds to my submission for the fourth [journal homework assignment](https://q.utoronto.ca/courses/336715/assignments/1209000) which required use of G:Profiler.

## Objective

The objective of this assignment was to use G:Profiler to analyze the provided [list of genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) and answer some questions about the results. In answering the questions, the hope is to become acquainted with G:Profiler.

## Time Commitment

|   Estimated   |   Actual    |
| ------------- | ----------- |
|  50 minutes   | 140 minutes |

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
        - **WikiPathways**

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

## Results

![gProfiler_hsapiens_2024-03-07_23-49-53](https://github.com/bcb420-2024/Ashenafee_Mandefro/assets/20289287/07bafb92-2863-496a-9edf-8474f58e9bb8)
**Figure 1**: The results of the G:Profiler query.

## Inquiry

### 1. What is the top term returned in each data source?

| Data Source | Top Term |
| ----------- | -------- |
| GO biological process | immune system process (GO:0002376) |
| Reactome | Immune System (REAC:R-HSA-168256) |
| WikiPathways | Allograft rejection (WP:WP2328) |

### 2. How many genes are in each of the above genesets returned?

| Data Source | Identifier | Genes |
| ----------- | ---------- | ----- |
| GO biological process | GO:0002376 | 2 776 |
| Reactome | REAC:R-HSA-168256 | 2 052 |
| WikiPathways | WP:WP2328 | 88 |

### 3. How many genes from our query are found in the above genesets?

| Data Source | Identifier | Genes |
| ----------- | ---------- | ----- |
| GO biological process | GO:0002376 | 290 |
| Reactome | REAC:R-HSA-168256 | 222 |
| WikiPathways | WP:WP2328 | 32 |

### 4. Can changing the g:profiler settings to limit the size of the returned genesets between 5 and 200 genes affect the results?

Yes because this will filter out any geneset that does not have $5 \leq T \leq 200$. This is a problem in our case because two of the three genesets we've looked at so far are filtered out with this constraint.

That is, limiting the size of the genesets to be between 5 and 200 genes removes both the GO biological process and Reactome genesets from the results since they have 290 and 222 genes, respectively.

### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

To get acquainted with the different subtypes, I looked up the dataset being used in class ([GSE240829](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE240829])) and went to its corresponding publication<sup>1</sup>. In that article, I searched for mention of "four" and found an article discussing the different subtypes of ovarian cancer<sup>2</sup>. The article mentions that the four molecular subtypes are **immunoreactive**, **differentiated**, **proliferative**, and **mesenchymal**.

Since the genes in our query are associated with immune system processes, I think this list represents the immunoreactive subtype. Furthermore, the paper mentions that the immunoreactive subtype is characterized by the expression of CXCL11, CXCL10, and CXCR3 - all of which are in our query<sup>2</sup>.

### 6. Is TFEC (ENSG00000105967) annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

To answer this question, I looked at the [tutorial](https://baderlab.github.io/CBW_Pathways_2023/gprofiler-lab.html#gprofiler-lab) for using G:Profiler. There I learned that this information would be found in the GEM file available for download. Once I'd downloaded the file and examined it, I found that it's structured letting me create a Python script to parse it and find the pathways that TFEC is associated with.

```py
from typing import List

import pandas as pd


class GeneOntologyTerm:
    def __init__(self, go_id: str, description: str):
        self.go_id = go_id
        self.description = description
    
    def __str__(self):
        return f'{self.go_id} - {self.description}'


def get_go_ids_for_gene(gene: str, gemfile: str) -> List[GeneOntologyTerm]:
    """
    Get the Gene Ontology (GO) terms for a given gene from a GEM file.

    Parameters:
    gene (str): The gene name or identifier.
    gemfile (str): The file path to the GEM file.

    Returns:
    List[GeneOntologyTerm]: A list of GeneOntologyTerm objects.
    """
    df = pd.read_csv(gemfile, sep='\t')
    filtered_df = df[df['Genes'].str.contains(gene)]

    go_terms = []
    for _, row in filtered_df.iterrows():
        go_terms.append(GeneOntologyTerm(row['GO.ID'], row['Description']))

    return go_terms
```
To answer this question, I ran the function above as follows:
```py
gemfile = 'gProfiler_hsapiens_3-7-2024_6-54-20 PM.gem.txt'
gene = 'TFEC'
go_terms = get_go_ids_for_gene(gene, gemfile)
for term in go_terms:
    print(term)
```
TFEC is associated with the following GO terms:

1. response to stimulus
2. response to stress
3. cellular response to stimulus
4. positive regulation of biological process
5. positive regulation of cellular process
6. biological regulation
7. regulation of biological process
8. regulation of cellular process
9. positive regulation of cellular biosynthetic process
10. positive regulation of biosynthetic process
11. positive regulation of macromolecule biosynthetic process
12. positive regulation of cellular metabolic process
13. positive regulation of metabolic process
14. positive regulation of macromolecule metabolic process
15. negative regulation of biological process
16. negative regulation of cellular process
17. regulation of cellular biosynthetic process
18. regulation of biosynthetic process
19. regulation of macromolecule biosynthetic process
20. regulation of gene expression
21. regulation of metabolic process
22. regulation of cellular metabolic process
23. regulation of macromolecule metabolic process
24. positive regulation of nitrogen compound metabolic process
25. negative regulation of metabolic process
26. negative regulation of cellular metabolic process
27. negative regulation of biosynthetic process

# Conclusions

This assignment was a nice, simple introduction to using G:Profiler. I liked how in addition to a clean interface that was pretty easy to navigate/poke around, there was also a tutorial provided on using G:Profiler in the way required for this homework. Furthermore, the format of data that could be outputted was easy to import into my makeshift Python script which gives me confidence on using this source for other pipelines (i.e., for the assignments in this course).

# What's Next?

- [x] [[Work on Assignment 2. | 9 ‐ Working through Assignment 2]]

# References

1. Gull N, Jones MR, Peng P-C, Coetzee SG, Silva TC, Plummer JT, Reyes ALP, Davis BD, Chen SS, Lawrenson K, et al. DNA methylation and transcriptomic features are preserved throughout disease recurrence and chemoresistance in high grade serous ovarian cancers. Journal of Experimental &amp; Clinical Cancer Research. 2022;41(1). http://dx.doi.org/10.1186/s13046-022-02440-z. doi:10.1186/s13046-022-02440-z

2. Integrated genomic analyses of ovarian carcinoma. Nature. 2011;474(7353):609–615. http://dx.doi.org/10.1038/nature10166. doi:10.1038/nature10166

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).