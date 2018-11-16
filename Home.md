## Instructions for **Hayai-Annotation Plants v1.0**

### Supported Platforms
* Linux
* Apple (MAC OSX)
### System Requirements
* 64-bit
* 8 GB (RAM)
### Third-party
Hayai-Annotation Plants requires a third-party software

1. Download [USEARCH](https://www.drive5.com/usearch/download.html)
   - Please read and accept USEARCH licence agreement 
     - select your Platform [Linux or Mac OSX]
     - recommended versions [v10.0.240 or v8.1.1861]

```
# Please change name usearch<version> to usearch

mv usearch<version> usearch
```
2. Install [R](https://cran.r-project.org/)
   - select your Platform [Linux or Mac OSX]

### Obtaining Hayai-Annotation Plants

Download file from GitHub

### Installing Hayai-Annotation Plants

```
# In <my_hayai_annotation> directory

$ R

# Install Hayai-Annotation Plants
> install.packages("hayai_1.0.tar.gz")

# Install database
> library(hayai)
> db()
```

### Running Hayai-Annotation Plants


```
# Make sure that usearch is in the same dir you type R

$ R

> library(hayai)
> hayai()
# Browser page will open
```

***
### Sample Test

##### Arabidopsis thaliana representative peptide sequences 
###### [Araport11_genes.201606.pep.repr.fasta.gz](https://www.araport.org/downloads/Araport11_Release_201606/annotation)