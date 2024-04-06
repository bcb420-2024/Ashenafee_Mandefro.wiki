# Introduction

This journal entry will document my progress through [Assignment 3](https://q.utoronto.ca/courses/336715/assignments/1208997).

## Objective

I will take the information I found on my dataset in [Assignment 2](https://github.com/bcb420-2024/Ashenafee_Mandefro/wiki/9-%E2%80%90-Working-through-Assignment-2), perform a non-thresholded GSEA, and visualize the results using [Cytoscape](https://cytoscape.org/) (more specifically, the [RCy3](https://bioconductor.org/packages/release/bioc/html/RCy3.html) package).


## Time Commitment

|   Estimated    |   Actual     |
| -------------- | ------------ |
|  360 minutes   | 700+ minutes (😔) |

# Content

## Summarizing Previous Assignments

I have copied my summary portion from Assignment 2 into Assignment 3 because I added a fair amount of background to the elements involved in the work (i.e., Cannabidiol, SARS-CoV-2). I'm unsure if this goes against any rules of academic integrity, and so I will be checking if this background portion (which is not explicitly mentioned in the rubric for this or the previous assignment but I believe is good to have) can stay very similar to the section from Assignment 2.

For this assignment, I spent less time worrying about summarizing the previous results and focused on brief descriptions of what happened at each phase while using the figures/plots to supplement the summary. I have left some sections as placeholders for now as they require some more analysis to generate the figures, and the data I'm loading in is before any of those necessary transformations.

## Preparing for the GSEA

### Configuring the Linter

As I got into writing new R code for this assignment, I had to re-configure the Linter because the indentation style by default is not what I normally use (2 versus my habit of 4). This is where I referred to my [9th journal entry](https://github.com/bcb420-2024/Ashenafee_Mandefro/wiki/9-%E2%80%90-Working-through-Assignment-2) to help me navigate configuring the Linter again - a nice use of the journal!

### Fetching the Gene Sets

From Lecture 10, I know that the gene sets available with GSEA are not the most recent and, as a result, lack some data. Through the lecture's guidance, I wrote a function for downloading the latest gene set from the Bader Lab (that adheres to our requirements). This function is only called if no `*.gmt` files exist in the `data/` directory.

### Building the GSEA Command

Since GSEA doesn't directly have an R interface, I constructed the locations of files/directories I would be working from by defining a variable for each, including:

- `gsea_executable`
- `gmt_file`
- `rank_file`
- `gsea_analysis_name`
- `gsea_output_dir`

However once it got to running the command, I kept running into the error below:
```bash
openjdk version "11.0.20.1" 2023-08-24
OpenJDK Runtime Environment (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04)
OpenJDK 64-Bit Server VM (build 11.0.20.1+1-post-Ubuntu-0ubuntu122.04, mixed mode)
Error: could not open `/home/rstudio/projects
/home/rstudio/projects
3/downloads/GSEA_4.3.3/gsea.args'
```
I'd suspected this was happening because my working directory had a space in the name (`/home/rstudio/projects/Assignment 3/`), but I didn't want to resort to changing the folder name as my first problem solving attempt. I used `sprintf` instead of `paste` to construct the command, and included single quotes to keep the space as a part of the larger argument it occurred in, but I kept facing the error above. I then came across `shQuote` which is a base R function that quotes "a string to be passed to an operating system shell," but this didn't work, even if I used it in conjunction with `sprintf`. Eventually I chose to rename my working directory to `Assignment_3` and the GSEA analysis begun.

From my experience in [Homework 5](https://github.com/bcb420-2024/Ashenafee_Mandefro/wiki/10-%E2%80%90-Getting-Started-with-GSEA), I know that this analysis will take a bit to run, so I just left it alone since my goal is to see if I've got everything working up until this stage anyways.

### Parsing GSEA Results

Like the questions we were asked in Homework 5, I looked for a way to parse that information in R from the GSEA results. I noticed that the "pretty" version of the results (i.e., the format accessible via the `index.html` file) get their data from the multiple `.tsv` files generated from the analysis. I loaded the overall reports for both conditions and computed the following values:

- Total Gene Sets
- Gene Sets (FDR < 25%)
- Gene Sets (p-value < 1%)
- Gene Sets (p-value < 5%)

I used these values to answer the questions outlined in the assignment handout.

## Working with Cytoscape

I want to get the bonus marks for automation for this assignment, and since I've already automated the GSEA step, I will try and do the same with the bits involving Cytoscape. I watched the lectures for Week 11 and used the [labs](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/create-enrichment-map-from-r-with-gprofiler-results.html#create-enrichment-map-from-r-with-gprofiler-results) from the Bioinformatics.ca website to guide me through this process.

### Functions I Made

The content from the guides was not enough to get through the pipeline, at least on the automation side. However, this was expected considering a bonus likely requires extra work/exploration. To accomplish the automation, I created the following functions:

- `ping_cytoscape`
- `install_cytoscape_apps`
- `upload_data_to_cytoscape`
- `create_enrichment_map`
- `export_enrichment_map`

In my analysis thus far, I have used all of the functions except `export_enrichment_map` because there is no straightforward way for Docker to communicate with files created on the host system. This is a side effect of the separate filesystems between the two. My idea for the future is to use relative paths (i.e., like `~/` on UNIX-based systems) to move the file into the shared volume between the host and the container. As a result of this hiccup, I could not fully automate this portion, but have discussed with Professor Isserlin during office hours and she had also mentioned this would be an issue (and could be overlooked for this portion).

### Creating a Cleaned Figure

My network had messy outputs and a lot of overlapping annotations to start with, and terms did not seem like they clustered according to up/downregulation. It wasn't immediately clear how to automate a way to select the "nice" parts of my network. To get the hang of what methods to use for this filtering, I used the Cytoscape desktop app to play around with filters until I settled on one that selected the nodes I was interested in.

**Topology Filter**: Select Nodes with at least 3 neighbours within 3 units of distance.

My next goal was to translate this into a CyREST command to add to my automation workflow. The issue with this though is when trying to use the filter command via CyREST, I can't figure out how a JSON string should be formatted to avoid errors on whether my input is a "correct" JSON or not. So far, I have tried:

- Using `httr` to manually create my `POST` request to execute the `filter create` command.
- Using `RCy3::commandPOST` to send my request.
- Using `RCy3::commandGET` to send my request.

Nothing has worked and it's weird because the command prompt within Cytoscape executes the function as I expect it to. I believe the issue comes down to encoding through the web request, but I've got no idea how to get past this... In looking at the response from `httr`, I have the following:

Error Type:
```
urn:cytoscape:ci:cyrest-core:v1:handle-json-command:errors:2
```

It also returned the location of the Cytoscape log (a bunch of Java errors) but I don't think those errors are useful to me beyond the content below because they dive into Cytoscape's implementation - something I can't control:

```
2024-04-04 11:09:39,019 [qtp1972563742-2832] ERROR org.cytoscape.application.userlog - Error parsing Filter JSON
2024-04-04 11:09:39,020 [qtp1972563742-2832] ERROR org.cytoscape.application.userlog - Task (org.cytoscape.command.internal.CommandExecutorTask@463748b3) status: Error parsing Filter JSON
2024-04-04 11:09:39,021 [qtp1972563742-2832] ERROR org.cytoscape.application.userlog - Exception executing task: Error parsing Filter JSON
java.lang.Exception: Error parsing Filter JSON
```

After messing around with the Swagger interface, I found out that I had to include the `name` parameter in the top level of the JSON request, and send it off using `jsonlite::fromJSON(...)` instead of passing either of a list, string, or output from `toJSON` as the request body. Below is the working implementation:
![image](https://github.com/bcb420-2024/Ashenafee_Mandefro/assets/20289287/b941e5fa-d757-4016-a971-ad72d9b2e608)

Another issue I kept running into was setting up the parameters correctly, even in R. My issues were mainly around the level of nesting to use since R requires I use some assortment of `list()` to achieve a JSON-like structure. To get a first step though, I begun to use `curl` to format my requests quickly from the command line, and then try and port them over in R. This was a good decision because the Swagger UI in Cytoscape is pretty slow and buggy, so I'm glad to have a more reliable and efficient option.

# Issues

## Overheating

*I'm making this entry from my phone*

For some reason when doing my work, my laptop had CPU temperatures of over 100°C... To avoid any permanent damage to my device, I've had to leave it off for a bit (right now it's just sitting while it cools down) since the heat is also causing battery to drain extremely quickly.

This doesn't happen often but when it has, I've had to hit pause on my work. It's surprising because usually it's handled tough workloads (M1 MacBook Air, which already is surprising for what it can take) but when it grinds to a halt, it's out of commission! I hope this doesn't push me too far off track for completing this assignment.

## Memory Issues

<img width="539" alt="image" src="https://github.com/bcb420-2024/Ashenafee_Mandefro/assets/20289287/991c63b0-e8d4-410d-b41e-cdc2e745fa1d">

I think my laptop is fast-tracking an explosive end of life :/

## Knitting

My final submission won't knit. There's not much time left before the deadline so I have just mentioned this in the Quercus. If I get something knitting I will re-upload, but at this point, all the hassle of trying automation has probably been cancelled out by the compounding late penalty.

# Questions

1. ~~When it asks for the method of GSEA, would the methods be listed under the lecture slides in the table that showed the citations for each tool/technique?~~

I did not ask this to the Professor, but after re-watching lecture 10 I believe that the methods of gene set enrichment analysis do come from the table shown in lecture. Examples are GSEA and GSVA.

2. How do I figure out which condition is `na_pos` and which is `na_neg` from the GSEA results?

# Conclusions

# What's Next?

- [ ] ...

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).