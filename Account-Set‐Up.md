**Date:** Tuesday 09/01/2023
# 1.0 Goal
1. To set up Github Repo and Github Wiki Page.
2. To download and try Docker container

**Estimated Time:** 2 hours\
**Time Taken:** 2 hours

# 2.0 Tasks Completed / Procedure
1. An issue was created on [BCB420 Student Wiki issues](https://github.com/bcb420-2024/Student-Wiki/issues) using username as the title. Within the issue, Github username and Official Name was provided. I was then added to my personal [repo](https://github.com/bcb420-2024/Michelle_Lin). This repo will house the development for assignments and journal entries for the BCB420.
2. My [personal Student Wiki Page](https://github.com/bcb420-2024/Michelle_Lin/wiki) was set up. Information includes an About Me section where I briefly introduce myself. A section with links to Journal Entries was also added.
3. Links to my personal repo and Wiki Home page was added to the main BCB420 W24 Student Wiki page.
4. Docker Desktop for Windows was downloaded and installed from [Docker official website](https://www.docker.com/products/docker-desktop/). 
5. Docker initial set up was tested as follows: 

    5.1.  Navigated to the working directory and in here, the docker base image with tag `winter-2024` was pulled from [Ruth Isserlin's DockerHub](https://hub.docker.com/r/risserlin/bcb420-base-image) and a new container built using the following command: `docker run -e PASSWORD=changeit  -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024`. 

    5.2. Logged onto `http://localhost:8787/` on web browser Google Chrome to connect to the Docker container.

    5.3. A R notebook file was edited and saved in file projects. 

    5.4. The container was terminated and it was ensured that the files created in the Docker container can still be found in its local location on labtop.
6. A journal entry detailing the Account SetUp process was added. 

# 3.0 Resources Used
Boris Steipe, Ruth Isserlin (2020) BCB420 - Computational System Biology - Unit 1 Chapter 3 Your Course Journal. https://bcb420-2024.github.io/General_course_prep/journal.html. Accessed on 09/01/2024

Boris Steipe, Ruth Isserlin (2023) BCB420 - Computational System Biology - Unit 2 R - Basics : Chapter2 Task 3 - Install Docker. https://bcb420-2024.github.io/R_basics/r_install.html#r_docker. Accessed on 09/01/2024


