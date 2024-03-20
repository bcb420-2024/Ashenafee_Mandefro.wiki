# Introduction



## Objective

Complete the 5th journal-associated homework assignment.

## Time Commitment

|   Estimated    |   Actual    |
| -------------- | ----------- |
|  120 minutes   |  minutes |

# Content

To start, I went to the manual provided with the course notes on how to "[Run GSEA from within R](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html)".

## Getting GSEA

When going to download the `.jar` for running GSEA, I created an account using my UofT credentials since this is an academic endeavour. After creating an account, I went to the [Downloads](https://www.gsea-msigdb.org/gsea/downloads.jsp) tab and chose to download the "GSEA v4.3.3 for the command line (all platforms)" version for use in an R script.

Similar to how the instructions have their setup, I created a directory in my course work folder for the GSEA CLI and placed the `gsea-cli.sh` file in that folder. However, I'm not entirely sure how this should work since all I've got available for my system  (macOS) is a `.app` which is essentially a folder, not an executable like a `.jar`.

## Writing the Script

After setting up the executables I would need, I created a new `.R` file in my "Homework 5" folder which would house all the code I needed to perform this analysis. Initially, the code consisted of the same code provided on the guide. However, I added my own comments after understanding (or at least, thinking I understood) the code to make it more of a learning opportunity.

Eventually, I decided to create an RMarkdown document because I wanted to document my thought process and workflow as I went through this homework piece and learned how to use GSEA.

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

## Insights

### General

**1. Explain the reasons for using each of the above parameters.**

**2. What is the top gene set returned for the Mesenchymal sub type?**

**3. What is the top gene set returned for the Immunoreactive subtype?**

### Mesenchymal Subtype

**1. What is its pvalue, ES, NES and FDR associated with it.**

**2. How many genes in its leading edge?**

**3. What is the top gene associated with this geneset.**

### Immunoreactive Subtype

**1. What is its pvalue, ES, NES and FDR associated with it.**

**2. How many genes in its leading edge?**

**3. What is the top gene associated with this geneset.**

# Conclusions


# What's Next?

- [ ] Work on Assignment 2.


# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).