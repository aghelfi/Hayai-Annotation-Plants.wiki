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

```
mkdir my_hayai_annotation
cd my_hayai_annotation
wget ftp://ftp.kazusa.or.jp/hayai-annotation/hayai_1.0.tar.gz
wget ftp://ftp.kazusa.or.jp/hayai-annotation/hayai_1.0.tar.gz.md5

# Recommended checksum to confirm the download was successful:
md5sum -c hayai_1.0.tar.gz.md5

# Must return *hayai_1.0.tar.gz.md5: OK*
```

### Installing Hayai-Annotation Plants

```
# In <my_hayai_annotation> directory

$ R

# Instructions to install R-packages dependencies
> install.packages(c('shiny', 'DT'))

# Install Hayai-Annotation Plants
> install.packages("hayai_1.0.tar.gz")
```

### Running Hayai-Annotation Plants


```
# Make sure that usearch is in the same dir you type R

$ R

> library(shiny)
> library(hayai)
> hayai()
# Browser page will open
```

***
