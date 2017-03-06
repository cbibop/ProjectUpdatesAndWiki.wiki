03/06/2017, 4:00-5:00pm EDT.
## Agenda:

* What is the best way to get Docker images to CodaLab?

  Options:

  1. Submitting Docker images with the submission bundle (must be less than 1GB in size).

    Pros: 
      1. Easy to implement.

    Cons:     
      1. May be hard to keep some images under 1GB in size since they rely on fat image processing libraries such as VTK, ITK etc.

  2. Uploading images to Docker repos (DockerHub, private repos) and providing image name in the submission file.

    Pros: 
      1. Don’t need to deal with uploading large files that can time out during update. Let “docker pull” command to deal with uploading. 
      2. Allows large docker images.

    Cons: 
      1. Makes submission process more complicated since it requires an additional step of uploading images to Docker repos. 
      2. Some participants may want to keep their images private. (Use private DockerHub repositories?)

  3. Uploading Dockerfile with submission and building images on the platform.

    Pros:
       1. Don’t need to deal with uploading large files.
       2. Allows large docker images.

     Cons:
       1. Requires hosting code on gitHub.
       2. Potential problems with building docker images.
       3. Some images may take long time to build

* How to deal with NIFTI and DSO segmentation formats at the same time for feature extraction.

* Standardizing format for running Docker images.
  1. Keeping segmentations in the same or separate directories from the original images.

* Challenge organization:
  1. Different algorithms extract the same features and report them on the leaderboard?
  2. How many patients are used?


***

02/22/16, 4:00pm-5pm EDT.
Attendees: Sandy, Dmitry Goldgof, Dmitry Cherezov and Artem
* Discussed feature challenge poster for F2F. Dmitry will start working on the abstract. Deadline is this week. Artem will write description of statistical measure and participants.
* Artem showed comparison of segmentation results between Dmitry's code and Columbia's algorithm for Duke's phantom data. For some nodules and insertion types, there is a large difference between two. Dmitry's algorithm overestimates nodule volumes sometimes a lot. This is probably because Dmitry's algorithm lacks LFS. It would be good to visualize nodules and figure out exactly what is going on.
* Discussed that for the F2F meeting it is better to focus on comparing algorithms against the Moist run.
* Next meeting is on Thursday, February 25th at noon Eastern time to discuss in more details preparation for the F2F meeting.

*** 

05/29/15, 3:00pm - 4:00pm EDT. Attendees: Jayashree, Dmitry Goldgof, Dmitry Cherezov, Binsheng, Sandy Yu, and Artem.
* Sandy learned how to say "grouper sandwich" in Russian.

Dmitry Cherezov updated on the status of corrupted DSOs:
* Some DSOs used in the challenge downloaded from TCIA are corrupted. The problem seems to come from affinity transformations used in nifty format.
* DSOs will need to be fixed and reuploaded to TCIA and NCIPhub.

Discussed future steps for dockerizing algorithms.
* A simple feature competition like volume calculation can be used as a proof of principle for running challenges with docker containers.
* Have to decide about the format of input and output for docker containers. Once the format is decided everyone's docker container should run using the same input and generate output in the same format (such as a csv file).
* Sandy brought an issue about dockerizing matlab code and licensing issues. According to Jayashree once matlab code is compiled into a binary, the licence is not needed.

Discussed feature competition:
* Ground truth is not needed. Codalab should be fine with it. Evaluation script can just do a simple classification calculation.


***


05/18/15, 3:00pm - 4:00pm EDT. Attendees: Jayashree, Dmitry Goldgof, Dmitry Cherezov, Binsheng, Yu and Artem. 

Artem updated the group on the status of "Active Bar" and docker containers:
* Now commands can be executed from web interface using codalab's "Active Bar" feature.
* These commands are executed inside a docker container.
* Segmentation programs will be installed inside docker containers and then run from docker containers.
* Jayashree found out that Microsoft researchers are using now codalab worksheets with different docker containers. Artem will look how to call different docker containers from codalab worksheet.

Yu brought an issue about using DCOM format for running segmentation challenges. 
* The current program EvaluateSegmentation supports only nifty format.
* MGH group should have scripts for converting DICOM to nifty
* In the future codalab should support several different formats including DICOM.

The group discussed the next steps:
* Yu is finishing his segmentation program and will send it to Artem. Artem will install it inside docker container.
* Slicer can be used as well for segmentation and other features. Artem will install it.

It was decided that initialization algorithms should be standardized:
* Different programs use different initialization algorithms (AIM, seed circles, ). 
* Three or four initialization algorithms will be supported by codalab. New algorithms will have to use one of the supported algorithms.
* Every group will send their initialization algorithm to Artem and Artem will implement them in codalab.


***

04/04/15, 3:00pm - 4:00pm EDT. Attendees: Jayashree, Dmitry Goldgof, Dmitry Cherezov, Binsheng and Artem.

Artem updated on the status of codalab
* Installation of Active Bar.
* Installation of docker container.
* Codalab already has option for running docker containers but it needs to be installed.

Discussed initialization algorithms for segmentation programs.
* Dmitry will send initialization procedure for his algorithm.
* Initialization algorithms should be standardized

***

04/20/15, 3:00pm - 4:00pm EDT. Attendees: Jayashree, Dmitry Goldgof, Dmitry Cherezov, Sandy, Binsheng, Yu and Artem.

Discussed how easy it is to modify Codalab to work on standalone workstations or AWS:
* Codalab design relies on Azure virtual storage and worker queues. It will take some effort to re-write that.
* This decision can be probably made later in the project.

Discussed what should be the next step in the project:
* Start importing segmentation algorithms into the cloud.
* Dmitry Cherezov will send Artem their segmentation program with statically compiled libraries.

Discussed how much human input is needed for initializing the algorithms:
* It seems that ePad will need to be used for providing starting points.

***


04/01/15, 3:00pm - 4:00pm EDT. Attendees: Jayashree, Dmitry Goldgof, Dmitry Cherezov, Sandy, Binsheng, Yu and Artem.

Artem showed new detailed results page.

Discussed which image formats should be supported:
* Currently evaluationSegmentation program supports only nifty.
* Sandy suggests that DSO should be the main format.
* Some kind of format converter will have to be implemented on the server.
* At some point DICOM should be supported too. It is where the field is moving.

Decided that current codalab implementation should be tested by all participating groups.
* Artem will send an email with instructions to everyone.
* Each group will submit their algorithm for evaluation.
* Jayashree will send a link to segmentation files.

***

03/23/15, 3:00pm - 4:00pm EDT. Attendees: Sandy, Dmitry Goldgof, Dmitry Cherezov, Binsheng and Artem.

Discussed cbibop's github webpage:
* Wiki pages should be Private vs. Public?
* Automatically send emails when wiki page is updated. Set it up in digest mode.

Discussed Codalab:
* Add a link from submission page to TCIA archive when it is ready.
* Add original results of the moist run to the leaderboard so that new results can be compared.
* How to address memory limitations of VM. May be VM can be reconfigured with more memory rather than setup from scratch.

Meet next time in a week to prepare for face-to-face meeting.

***

03/09/15. Google hangout meeting. Discussed different ways to improve cbibop's codalab appearance:
* Replace front figure for the competition with a lung figure.
* Change style theme for the front page.
* May be change name from codalab to cbibop
* Let other people test segmentation submission.

01/08/15 Wiki page is created.

