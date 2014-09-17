### Create a New Experiment
* In Google Chrome, navigate to http://localhost/admin/expecon/experiment/ to open the _Select experiment to change_ page and click _Add experiment_
* Select and experimenter (usually this will be _admin_) and enter a name for the experiment.
* Click save at the bottom right of the page.

### Modify an Experiment
* Open the _Change Experiment_ page by clicking on the experiment in the _Select experiment to change_ page
* The experiment can be modified by editing the code in the text boxes on the _Change Experiment_ page. During experiment development, it is recommended to use a separate text editor and copy and paste the code into the required text boxes.
* An existing experiment, such as one of the example experiments on the [project website](http://redwoodadmin.github.io/RedwoodFramework/), can be uploaded by clicking _Choose File_, selecting the .json file, and then clicking _Upload Experiment_.

### Run an Experiment
* On the _Change Experiment_ page, scroll down to _Sessions_ and check that at least one session exists. If not, click _Add another Session_ and then click save or press ctrl+s. Note the session ID number.
* Click _View on site_ to open the admin page for this experiment.
* Select a configuration file to use for the experiment. Configuration files are specific to each experiment and and example configuration file is provided with each example experiment.
* Click _Reset Session_
* From different browser tabs/windows or from different client machines, navigate to http://localhost/session/<sessionId>/subject/<subjectId> to open each of the subject pages.
  * sessionId: the session ID number displayed under _Sessions_ on the _Change Experiment_ page.
  * subjectId: a different number for each subject (usually starting at 1 and increasing incrementally)
* On the admin page, click _Start Session_

### Next Steps
[[Example Walk-through|Discrete Matrix Walkthrough]]