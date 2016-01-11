## Project Plan:
(for this quarter)

Last update: 7/13/2015

**Infrastructure**
* Get basic version of C-BIBOP set up using the sponsored account (Azure) - done.
* Set up the QIN feature comparison challenge - in progress
* Work towards an entirely cloud-based challenge  
* Add image viewer (perhaps ePad, as funded through CBIIT contract) 
* Add more statistical analysis tools
* Add web-based challenge creator (instead of uploading challenge bundles)


**Lung challenge**
* Ability to parse TCIA shared lists - in progress
* Dockerize Moffitt segmentation algorithm -in progress
* Stanford to Dockerize nodule segmentation algorithm -in progress
* Identify basic open source lung field segmentation algorithm
* Stanford has volunteered to test the lung Slicer CLI algorithm. Artem can worth with Sandy to evaluate. If acceptable, can Dockerize



**MRI T1 mapping**
* QIBA data
* Dockerize Slicer and Freesurfer
* Identify other versions (e.g. Julia)


**Supporting challenges:**
* Support QIN feature comparison challenge
* Potential joint QIN/QIBA challenge

**Publications:**
* JDI -rewrite based on comments (Remove emphasis on infrastructure)
* work on new manuscript that described c-bibop (with new infrastructure)



## Useful information
A mailing list for containers and workflows:
https://list.nih.gov/cgi-bin/wa.exe?A0=itcr-cont-api-wg

***

Link to Azure VM codalab website: [medici4.cloudapp.net:8000](http://medici4.cloudapp.net:8000)

***

Instructions for preparation and submission of segmentation files for codalab evaluation: https://docs.google.com/document/d/1vnHXbtdzKnb6oJIJ6sU2FDRqRfJn18hwfSg8LWoSCFY/edit?usp=sharing

Adding a disk to Azure VM: https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-how-to-attach-disk/


***

Useful software to explore for codalab:
* http://azure.microsoft.com/en-us/documentation/articles/machine-learning-r-csharp-web-service-examples/
* http://shiny.rstudio.com/gallery/
* https://brainbrowser.cbrain.mcgill.ca/
* https://github.com/xtk/X
* https://github.com/commontk/dcmjs

***
Setting up codalab on Azure: https://docs.google.com/document/d/19BFlHuXVlQEm8CZcisO6ppyG1f4Y6NhhGLrEi5-wWVE/edit?usp=sharing
