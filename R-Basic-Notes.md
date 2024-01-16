# R Basics Module

## Installing R and RStudio
**Estimated Required Time:** 30 mins\
**SESSION 1:**\
**Start Time:** Tuesday 16/01/2024 11:30am \
**End Time:** Tuesday 16/01/2024 12:38am 
**Progress:** Completed up to Task 5 activity

### Docker
- **container**: instance of an image - self-contained
- **image**: a state/ blueprint that is built based on a set of instructions but consists of an operating sysyem, installed packages and programs
- **volume**: links the drive on the container to drive on host system. Thus, allows users to save data even after the container was closed.\
_Note: Save files to_ `home/rstudio/projects` 

! Note package history for Genetics was not found

#### Exercise 2.11.1
`seqinr::words(3, c("A", "G", "C", "U"))` generates all the possible 3 letter words from the alphabet ("A", "G", "C", "U"). The results are as follows:

`[1] "AAA" "AAG" "AAC" "AAU" "AGA" 
 [6] "AGG" "AGC" "AGU" "ACA" "ACG" 
[11] "ACC" "ACU" "AUA" "AUG" "AUC" 
[16] "AUU" "GAA" "GAG" "GAC" "GAU"
[21] "GGA" "GGG" "GGC" "GGU" "GCA"
[26] "GCG" "GCC" "GCU" "GUA" "GUG"
[31] "GUC" "GUU" "CAA" "CAG" "CAC"
[36] "CAU" "CGA" "CGG" "CGC" "CGU"
[41] "CCA" "CCG" "CCC" "CCU" "CUA"
[46] "CUG" "CUC" "CUU" "UAA" "UAG"
[51] "UAC" "UAU" "UGA" "UGG" "UGC"
[56] "UGU" "UCA" "UCG" "UCC" "UCU"
[61] "UUA" "UUG" "UUC" "UUU"`


## Class Notes: 
- & vs && 
- | vs ||
- regex
- an abstraction can be a network- node: proteins, connection: interactions
- using which
- apply and lapply functions

# Acknowledgements
Boris Steipe, Ruth Isserlin (2023) BCB420 - Computational System Biology - Unit 2 R - Basics : Chapter2 Task 3 - Install Docker. https://bcb420-2024.github.io/R_basics/r_install.html#r_docker. Accessed on 16/01/2024