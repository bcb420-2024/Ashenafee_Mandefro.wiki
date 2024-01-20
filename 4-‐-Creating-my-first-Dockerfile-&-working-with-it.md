# Introduction

This entry corresponds to my submission for our first [journal homework assignment](https://q.utoronto.ca/courses/336715/assignments/1208999). Initially I had some confusion in terms of how to calculate fold change, but given the context of the instructions (i.e., installing `DESeq2), I figured at some point we're meant to use it (and so that's what I did).

## Objective

To complete the first 'content-based' journal assignment (i.e., one that's not focused on setup).

## Time Commitment

|   Estimated   |   Actual   |
| ------------- | ---------- |
|   45 minutes  | 60 minutes |

# Content

## Setting up the Dockerfile

I started out working with the Dockerfile by referring to the lecture slides on [Docker](https://q.utoronto.ca/courses/336715/files/29619561?module_item_id=5347948) to get a sense of how to structure the Dockerfile. It took more referring to the lecture notes than I thought since I hadn't created Dockerfiles prior. I was also stuck for a long time but it turns out I had forgotten a backslash in my Dockerfile, messing up the entire setup!

The final Dockerfile I used to create the image is as follows:
```dockerfile
FROM risserlin/bcb420-base-image:winter2024-arm64

# Install pheatmap
RUN install2.r \
    -d TRUE \
    -r "https://cran.rstudio.com" \
    pheatmap

# Install DESeq2
RUN R -e 'BiocManager::install(c("DESeq2"))'
```
You can also download the Dockerfile [here](https://github.com/bcb420-2024/Ashenafee_Mandefro/blob/main/Homework%201/Dockerfile). I created the image using the following command with my terminal already focused on the directory containing the Dockerfile:
```sh
docker build -t bcb410-a1 .
```

## Running the Container

After creating the container successfully, I ran it the same as we've been running the course base image, just with the image name modified. The command I ran is below but this time with the directory being the directory where I plan to keep all of my content for this course.
```sh
docker run -e PASSWORD=password -v "$(pwd)":/home/rstudio/projects -p 8787:8787 bcb410-a1
```

## Completing the R Portion

The great part was that doing the actual R coding didn't take the most amount of time. However, I found it difficult to paint some sort of 'narrative' alongside the code, given the RNotebook format.

I was also having some troubles with getting to fold change since `DESeq2` outputs log2 fold change. After hitting this little roadblock, I decided to step away from this homework. I came back to it a couple hours later (pausing the duration I spent on this work) and it turns out all I had to do was take my fold change output from `DESeq2` and raise it to the power of 2. The code I used to do this is below:
```r
results$foldChange <- 2^results$log2FoldChange
```
Where `results` is the `DESeq2` object, `foldChange` is the column I created to store the fold change values, and `log2FoldChange` is the column that `DESeq2` outputs.

# Conclusions

Getting into the rhythm of this course is getting interesting, especially since I'm now getting to dive further in to working with Docker and R. One annoyance though is how verbose/long some documentation gets, like the `DESeq2` documentation. I'm sure it's useful, but I found it frustrating to sift through (i.e., through running `??DESeq` in RStudio). I feel like it'll get less annoying as I do this more and more (and get used to the language), but right now I'm not the biggest fan.

# What's Next?

- [ ] Study for the quiz next week on R by going through the course materials.

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).