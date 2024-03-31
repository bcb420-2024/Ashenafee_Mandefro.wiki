# Introduction

This journal entry will document my progress through [Assignment 3](https://q.utoronto.ca/courses/336715/assignments/1208997).

## Objective

I will take the information I found on my dataset in [Assignment 2](https://github.com/bcb420-2024/Ashenafee_Mandefro/wiki/9-%E2%80%90-Working-through-Assignment-2), perform a non-thresholded GSEA, and visualize the results using [Cytoscape](https://cytoscape.org/) (more specifically, the [RCy3](https://bioconductor.org/packages/release/bioc/html/RCy3.html) package).


## Time Commitment

|   Estimated    |   Actual    |
| -------------- | ----------- |
|  360 minutes   | ... minutes |

# Content

## Summarizing Previous Assignments

I have copied my summary portion from Assignment 2 into Assignment 3 because I added a fair amount of background to the elements involved in the work (i.e., Cannabidiol, SARS-CoV-2). I'm unsure if this goes against any rules of academic integrity, and so I will be checking if this background portion (which is not explicitly mentioned in the rubric for this or the previous assignment but I believe is good to have) can stay very similar to the section from Assignment 2.

For this assignment, I spent less time worrying about summarizing the previous results and focused on brief descriptions of what happened at each phase while using the figures/plots to supplement the summary. I have left some sections as placeholders for now as they require some more analysis to generate the figures, and the data I'm loading in is before any of those necessary transformations.

## Preparing for the GSEA

### Configuring the Linter

As I got into writing new R code for this assignment, I had to re-configure the Linter because the indentation style by default is not what I normally use (2 versus my habit of 4). This is where I referred to my [9th journal entry](https://github.com/bcb420-2024/Ashenafee_Mandefro/wiki/9-%E2%80%90-Working-through-Assignment-2) to help me navigate configuring the Linter again - a nice use of the journal!

### Fetching the Gene Sets

From Lecture 10, I know that the gene sets available with GSEA are not the most recent and, as a result, lack some data. Through the lecture's guidance, I wrote a function for downloading the latest gene set from the Bader Lab (that adheres to our requirements). This function is only called if no `*.gmt` files exist in the `data/` directory.

# Conclusions

# What's Next?

- [ ] ...

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).