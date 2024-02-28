# Introduction

This entry corresponds to my submission for the second [journal homework assignment](https://q.utoronto.ca/courses/336715/assignments/1208998). 

## Objective

## Time Commitment

|   Estimated   |    Actual   |
| ------------- | ----------- |
|  120 minutes  | 360 minutes |

# Content

## Background Research with Gemini

Looking at the GitHub wiki for students, I was a bit confused as to what resources could 'remain' (since there was already eight sources at the time of writing). To overcome this, I started off by having a conversation with [Google Gemini](https://gemini.google.com/app) (specifically Gemini **Advanced** which runs the Ultra 1.0 model).

From its initial response, [Ensembl](https://useast.ensembl.org/index.html) was the first result but I didn't think this was too helpful as it's an all-encompassing database like the NCBI's services, and as a result, it often aggregates information from sources (i.e., like GO). However, I found that the Ensembl ontologies link to a service called [QuickGO](https://www.ebi.ac.uk/QuickGO/). Despite this finding, I was worried if this source counted because it links to the Gene Ontology website (so I wasn't sure if this could be considered a 'novel' database/source).

After some more back and forth prompting, I realized that this was a dead end and I would likely run into the chat hallucinating soon. This is when I parted ways with Gemini to do my own research as now I had a basic idea of what to do and a large list of resources I could look into for more information/guidance. Feel free to view the entire conversation with Gemini [here](https://g.co/gemini/share/cc088aa08a62).

*Note: Gemini Advanced is a paid service, but I'm currently on the 2-month trial plan offered as a part of Google's launch bonus of the Ultra 1.0 model. You can learn more about the trial/subscription plan [here](https://arc.net/l/quote/cryfefsv).*

## Going Through Databases

![image](https://github.com/bcb420-2024/Ashenafee_Mandefro/assets/20289287/1f0e3117-2d65-4517-bbad-9f1c75d88ec2)
To preface this section, the search for a good source took quite some effort, as you can tell by the amount of tabs... 😅

From my searching through Gemini and some external research as well (mainly clicking through the sources of the larger databases), I found the following services:

**[AllianceMine](https://www.alliancegenome.org/bluegenes/alliancemine)**

This resource comes from the same family of databases (see HumanMine below) as the other "-Mine" browsers. I didn't pursue this one further because it has an assortment of data across species, and after finding HumanMine, I found that this would've been redundant and less specific, if anything.

**[Alliance of Genome Resources](https://www.alliancegenome.org/)**

This is a database that aggregates information from several sources (including WormBase, FlyBase, ZFIN, and MGI). It's a good resource for finding information on genes across species, and was familiar to PubMed/Ensembl in terms of browsing/finding information on a gene. However, it provides a better UX (in my opinion) to the other two sources which is why it was more promising (and it has an API).

**[AmiGO 2](https://amigo.geneontology.org)**

Although this browser was simple enough, I believe it falls under "Gene Ontology (GO)" which we cannot use as a source. Furthermore, it wasn't immediately clear which info lies where on a page for a gene.

**[DAVID](https://david.ncifcrf.gov/home.jsp)**

This felt extremely out of date in terms of UI. Furthermore, searching for genes almost always requires conversion of the inputted ID (but the converted result was usually the same as the initial input). However, there is an API available, but even this has limits on it and would require the use of delays to avoid being rate-limited.

**[Ensembl Genome Browser](https://useast.ensembl.org/)**

The Ensembl database has a wealth of information available and has become pretty intuitive to browse given all the exposure I've had with it so far. However, it did not contain any information on possible diseases a gene can be associated with on the page for the gene. I'm sure the information is available elsewhere on the database, but I was looking for a more straightforward approach.

**[GenBank](https://www.ncbi.nlm.nih.gov/genbank/)**

I've worked a **lot** with GenBank through my BCB330 project, so browsing it was very simple. Furthermore, it had the associated disease phenotypes available (under "Associated conditions" which made it a bit tricky to find), but nothing beyond the name of the condition and its identifiers (for searching on MedGen, OMIM, etc.).

**[HUGO Gene Nomenclature Committee (HGNC) Gene Names](https://www.genenames.org/)**

The HGNC Gene Names database didn't have any of the data needed for annotation. Despite this, the pages for the genes have links to several external databases that are specialized for annotation which makes this resource useful for finding the right database to use (i.e., it's a good starting point). I also found it useful because it aggregates the standardized identifiers for genes in one place. For human genes, this is the HGNC ID (takes the format `HGNC:###`, for example, `HGNC:10012` for Rhodopsin). It was through searching HGNC that I found lots of these sources!

**[HumanMine](https://www.humanmine.org/humanmine)**

Similar to Ensembl and GenBank, HumanMine aggregates lots of information on a given gene under one page. Additionally, it goes beyond the other two sources by easily letting you add more information to each of the sections (i.e., you can add more columns to the table of information on the disease implications, going beyond OMIM ID to even include the type of allele that's implicated). Finally, I also found the UX to be quite pleasant for a database browser, given the archaic nature of many of these databases (which is fair, considering 'looks' are not the priority for these services).

**[Monarch Initiative](https://monarchinitiative.org/)**

With probably the best UX on this list (in my opinion), the Monarch Initiative browser acts as a knowledge graph for genes. It's mainly meant for finding relationships between genes and diseases across species, but it also includes information on the gene's molecular function, biological processes, and cellular components. I think it would be useful for doing comparisons between genes/ontological domains and finding relationships between them. However, the API does not seem to be as robust as the other services and I cannot figure out how to fetch the required information using it.

**[Open Targets Genetics](https://genetics.opentargets.org/)**

This service does not offer tools/data related to the scope of the assignment. The information mainly revolves around finding studies that have been done on a gene and the associated diseases, and it aggregates this information in a way where the disease traits are extracted, along with any statistics associated with the gene + trait.

**[PANTHER](https://www.pantherdb.org/)**

I've used PANTHER in HMB310: Laboratory in Neuroscience to classify which ontologies were most prevalent across a set of genes which were significantly differentially expressed in SH-SY5Y cells treated with retinoic acid. It was useful for building simple pie charts/bar graphs on this information (i.e., what proportion of the input list are involved in "microtubule cytoskeleton organization", for example), but it does not contain information on the diseases a gene might be implicated in.

**[Rat Genome Database (RGD)](https://rgd.mcw.edu/)**

Although explicitly named for rats, I came across this database (and added it to my list of things to search) when I was browsing the [Alliance of Genome Resources browser](https://www.alliancegenome.org/bluegenes/alliancemine). It mentioned one of the sources it was pulling from was RGD, so I decided to check it out. It contains information aggregated from other sources and does include ontology + disease associations (ClinVar, CTD, MGI, OMIM). However, since it's a database with a focus on rats, my worry is some things will be missing (i.e., the human-specific diseases that a gene might be implicated in)/not available because I would assume the priority of update goes to rat-specific information and human-specific content is added as an afterthought.

---

I examined all of these sources in an unorganized fashion, often jumping between services and adding new ones to the list as I ran into them. However, I did check out each of their capabilities by querying for "RHO" (or "rhodopsin" - generally looking for [this](https://www.ncbi.nlm.nih.gov/gene/6010) gene) and going through the results for their respective entries on rhodopsin. For each service, I checked if they included the following:

**Gene Ontology (GO) Information**
- Do they include molecular function?
- Do they include biological processes?
- Do they include cellular components?

**Disease Information**
- Is there information on which diseases the gene might be implicated in?

Below are the results of my examination using RHO:

| Service | Molecular Function | Biological Process | Cellular Component | Disease Information |
| ------- | ------------------ | ------------------- | ------------------- | ------------------- |
| AllianceMine | ✅ | ✅ | ✅ | ✅ |
| Alliance of Genome Resources | ✅ | ✅ | ✅ | ✅ |
| AmiGO 2 | ✅ | ✅ | ✅ | 🚫 |
| DAVID | ✅ | ✅ | ✅ | ✅ |
| Ensembl Genome Browser | ✅ | ✅ | ✅ | 🚫 |
| GenBank | ✅ | ✅ | ✅ | ✅ |
| HGNC Gene Names | 🚫 | 🚫 | 🚫 | 🚫 |
| HumanMine | ✅ | ✅ | ✅ | ✅ |
| Monarch Initiative | ✅ | ✅ | ✅ | ✅ |
| Open Targets Genetics | 🚫 | 🚫 | 🚫 | 🚫 |
| PANTHER | ✅ | ✅ | ✅ | 🚫 |
| Rat Genome Database (RGD) | ✅ | ✅ | ✅ | ✅ |

## HumanMine

#### 1. What sort of data is it? What sort of information does it offer us?

HumanMine is a database that aggregates information on human genes from multiple sources (similar to PubMed and Ensembl). It offers information on the different ontological domains (molecular function, biological process, cellular component) and the diseases a gene might be implicated in.

In addition to these features, it also offers integrated browsers for genomic features with tables of features like introns, exons, transcripts, and UTRs, for example. There's also features to examine homology, pathways, interaction browsers (i.e., for networks), and more!

#### 2. When and where was it published? Was it published?

HumanMine is a relatively new database, and it's a part of the InterMine project. The InterMine project aims to provide a standard interface for accessing and manipulating complex biological data, with support for fine levels of querying through its query builder interface, shared by all the "-Mine" databases. HumanMine takes the InterMine platform, and tailors the data it hosts to human genes.

The corresponding paper for HumanMine was published on July 12, 2022 in "Database", whereas the InterMine project has been around for longer, with it being published in "Bioinformatics" on September 27, 2012. The citations for both projects are below:

**HumanMine**

Lyne, R., Bazaga, A., Butano, D., Contrino, S., Heimbach, J., Hu, F., Kalderimis, A., Lyne, M., Reierskog, K., Stepan, R., Sullivan, J., Wise, A., Yehudi, Y., & Micklem, G. (2022). HumanMine: advanced data searching, analysis and cross-species comparison. In Database (Vol. 2022). Oxford University Press (OUP). https://doi.org/10.1093/database/baac054

**InterMine**

Smith, R. N., Aleksic, J., Butano, D., Carr, A., Contrino, S., Hu, F., Lyne, M., Lyne, R., Kalderimis, A., Rutherford, K., Stepan, R., Sullivan, J., Wakeling, M., Watkins, X., & Micklem, G. (2012). InterMine: a flexible data warehouse system for the integration and analysis of heterogeneous biological data. In Bioinformatics (Vol. 28, Issue 23, pp. 3163–3165). Oxford University Press (OUP). https://doi.org/10.1093/bioinformatics/bts577

#### 3. Is this annotation set updated regularly or is it a static source?

The HumanMine database is updated regularly from external sources (as it aggregates all the data together under one interface). The database was last updated on February 2022, and information on the versions on each dataset/source used also has their last update date available as well.

#### 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

All the data that HumanMine has available can be accessed through its [web app](https://www.humanmine.org/humanmine). Advanced queries can be created using the [Query Builder](https://www.humanmine.org/humanmine/querybuilder) which allow for fetching only the specified attributes of the data that are needed.

Furthermore, basic searching (i.e., for those who aren't acquainted with the data model structure) can be done using the [InterMine browser](http://data-browser.apps.intermine.org/) with the HumanMine selected as the "mine" to browse. Through accessing the InterMine browser, the GO annotation data can be downloaded by:

1. Selecting `HumanMine` as the "Mine".
2. Selecting `GO Annotation` as the "View" to focus on.
3. Clicking the "Export" button on the table that loads at the bottom of the page.

![image](https://github.com/bcb420-2024/Ashenafee_Mandefro/assets/20289287/cff42dbb-0dd0-41c2-a922-b99c21ab0f09)

#### 5. How is the data formatted and released? Does it exist in some sort of standard file format?

The data format can be selected through the InterMine interface when the "Export" button is clicked. It can be downloaded in `.tsv` or `.csv` format which are both standard forms with common delimiters that have parsers in many languages for data science.

![image](https://github.com/bcb420-2024/Ashenafee_Mandefro/assets/20289287/65981aa3-c7b4-4539-aa4c-20b206012367)

#### 6. What identifiers are associated with these annotations?

For the gene ontology terms, the identifiers are the same ones from GO (i.e., `	GO:0000139` for "Golgi membrane"). For the diseases, the identifiers are the same ones from OMIM (i.e., `OMIM:136880` for "FUNDUS ALBIPUNCTATUS").

# Conclusions

At first I found this assignment/task confusing to jump into, especially given that at some point, different databases will cross-reference the same data. This left me wondering how I could possibly find something that wasn't listed on the wiki.

However, this also led me to explore many new sources/apps/tools that I never would've had the chance to, as I typically default to GenBank/Ensembl for this sort of work. I found that for the data required, the HumanMine database provides it in a friendly way with API access as well! Seeing that I wanted to learn to use something new, HumanMine will be how I proceed for fetching data from here on out.

# What's Next?

- [ ] Catch up with lectures

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).