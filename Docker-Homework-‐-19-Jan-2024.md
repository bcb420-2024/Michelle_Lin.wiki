**Date:** Thursday 19 January, 2024
# 1.0 Goal
1. To create a Docker file
2. To create R notebook to perform basic tasks

**Estimated Time:** 1.5 hour \
**Time Taken:** 2.5 hours

# 2.0 Tasks Completed / Procedure
1. A Dockerfile was created with the [BCB420 Winter 2024 base image](https://hub.docker.com/r/risserlin/bcb420-base-image) and packages [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html), [pheatmap](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf) were downloaded. 
2. The Docker image was built using the following command `docker build . -t new-18012024-dockerimage`
3. A new container for the updated image was built with the following command `docker run -e PASSWORD=changeit  -v ${PWD}:/home/rstudio/projects -p 8787:8787 new-18012024-dockerimage:latest`
4. In the new container, a R Notebook was created and code for the following tasks were implemented:- a 5*10 matrix containing random integers, the rows were labelled Gene 1 through 5 and the columns were labelled Cond1 through Cond5 and Ctrl1 through Ctrl5, in order. The average expression in Condition and Control were calculated and then the log fold-change between the Control Group and Condition Group was calculated.

# 3.0 Notes
- **DockerFile** : a textfile that contains instructions on the creation of a Docker Image\
-- command: `DIRECTIVE argument`
- To Build Docker Image: `docker build . -t <image name>`

# 4.0 Reflection
It was a bit difficult trying to navigate how to create building a Dockerfile and required some reading to better understand the Docker system. I will need to also review R. 

# Resources Used
Boris Steipe, Ruth Isserlin (2023) BCB420 - Computational System Biology -Chapter8: https://bcb420-2024.github.io/R_basics/r-data-frames.html#data-frames 

Sundaray H. (2023) How to Build a Docker Image With Dockerfile From Scratch. https://kodekloud.com/blog/how-to-build-a-docker-image/ 

BCB420: Base Image - https://hub.docker.com/r/risserlin/bcb420-base-image 

Ko Chiu Yu (2019) Technical Analysis With R https://bookdown.org/kochiuyu/Technical-Analysis-with-R/random-number.html
