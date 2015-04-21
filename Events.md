04/20/15, 3:00pm - 4:00pm EDT. Attendees: Jayashree, Dmitry Goldgof, Dmitry Cherezov, Sandy, Binsheng, Yu and Artem.

Discussed how easy it is to modify Codalab to work on standalone workstations or AWS:
* Codalab design relies on Azure virtual storage and worker queues. It will take some effort to re-write that.
* This decision can be made later in the project.

Discussed what should be the next step in the project:
* Start importing segmentation algorithms into the cloud.
* Dmitry Cherezov will send Artem their segmentation program with statically compiled libraries.

Discussed how much human input is needed for initializing the algorithms:
* It seems that ePad will need to be used for providing starting points for the algorithms.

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



