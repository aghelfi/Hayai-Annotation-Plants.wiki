# Instructions for **Hayai-Annotation Plants v1.0.1**

### Supported Platforms
* Linux
* Apple (MAC OSX)
### System Requirements
* 64-bit
* 8 GB (RAM)
***

### DockerHub 
#### There are license issues with USEARCH on Docker Container (we are working on a solution)
* Windows users, please check Hayai-Annotation Plants on [DockerHub]
***

### Dependencies
Hayai-Annotation Plants requires USEARCH, for sequence alignment, and R software environment.

1. Download [USEARCH](https://www.drive5.com/usearch/download.html)
   - Please read and accept USEARCH licence agreement 
     - select your Platform [Linux or Mac OSX]
     - recommended versions [v10.0.240]

```
# Please change name usearch<version> to usearch

mv usearch<version> usearch

# Make sure you can run usearch
$ chmod 755 usearch

# Test usearch with the following command
$ usearch

# If there is a message:
-bash: usearch: command not found

# Create an alias:
alias usearch=./usearch

# You should see a message like the one below:
usearch v10.0.240_i86osx32, 4.0Gb RAM (8.6Gb total), 4 cores
(C) Copyright 2013-17 Robert C. Edgar, all rights reserved.
http://drive5.com/usearch

```
2. Install [R](https://cran.r-project.org/)
   - select your Platform [Linux or Mac OSX]

***
### Obtaining and Installing Hayai-Annotation Plants

##### Download Hayai-Annotation Plants (ftp://ftp.kazusa.or.jp/pub/hayai/hayai-annotation/plants/hayai_1.0.1.tar.gz)
###### Whenever possible use ETHERNET connection to install the database; they are 4 files with ~ 2GB each
```
# Alternatively Hayai-Annotation Plants can be downloaded from command line:

wget ftp://ftp.kazusa.or.jp/pub/hayai/hayai-annotation/plants/hayai_1.0.1.tar.gz
 
# After installing R, type R in the same directory of hayai_1.0.1.tar.gz file.

$ R

# Install dependencies

> install.packages("shiny")
> install.packages("DT")

# Install Hayai-Annotation Plants

> install.packages("hayai_1.0.1.tar.gz")

# Please wait a little bit, it can take a while to install (10 ~ 15 min).

# Install database

> library(hayai)
> db()
```

##### For Mac users, if this error message 'Couldn't connect to server'

Please install FTP in your Mac, but first install homebrew to make it easy, thus type:

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
 
# After that install inetutils

$ brew install inetutils

# After that change the privilege of the following directory to allow FTP installation
Type in the terminal window:

$ whoami
<yourname>

$ sudo chown -R <yourname> /usr/local/share/man/man8

# Install  FTP
$ brew install tnftp

```
***
### Running Hayai-Annotation Plants


```
# Make sure that USEARCH is in the same directory you type R or proceed as explained below.

# In order to make Hayai-Annotation Plants works in any directory, edit the file ~/.bash_profile and add the following line

export PATH="/Dir/where/you/have/usearch:$PATH"

# After that reload bash_profile

$ source ~/.bash_profile

# Start R

$ R
> library(hayai)
> hayai()

# Browser page will open

# When all analysis are done, to end Hayai-Annotation Plants, please type:
Ctrl+C (terminal screen), then a prompt will show, then type:
> q()
```



#### How to use
Hayai-Annotation Plants [Tutorial](https://github.com/kdri-genomics/Hayai-Annotation-Plants/blob/08d58c3f2758b9fda4da00377087a92c9ef4317e/Hayai-Annotation%20Plants%20Tutorial.pdf)
      
***
#### Demo data is available [here](ftp://ftp.kazusa.or.jp/pub/hayai/hayai-annotation/plants/sample.fasta)
***
#### Sample data used in the manuscript is available from Araport11
##### Arabidopsis thaliana representative peptide sequences 
###### [Araport11_genes.201606.pep.repr.fasta.gz](https://www.araport.org/downloads/Araport11_Release_201606/annotation)
***
####### If you have any problem to install or run Hayai-Annotation Plants, please post in GitHub - Issues or email andreaghelfi@kazusa.or.jp