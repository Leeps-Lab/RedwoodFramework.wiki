# Installation
First, redwood needs to be installed on a server. The server can be either a physical machine or a virtual machine. Redwood has been developed and tested on Windows 7 and Ubuntu Linux although other flavors of Windows and Linux should also work with a possibly modified setup procedure. The installation instructions can be found at these links for [[Windows|Windows Server Setup]] and [[Ubuntu|Ubuntu Server Setup]].

# Framework Structure
Redwood consists of three main components: 

1. Django web application  
All pages are served by a Django web application. The admin portal of this application is where experiments can be created and edited.  
URL to admin portal: http://_\<server-name\>_/admin/

2. Experiment pages  
These are the pages that are created for a particular experiment, including the admin and subject pages.  
URL to admin page: http://_\<server-name\>_/session/_\<session-id\>_/admin  
URL to subject pages: http://_\<server-name\>_/session/_\<session-id\>_/subject/_\<subject-id\>_

3. Router  
This is a standalone application that transfers messages between clients during a running experiment.
During a running experiment, the client browsers (admin and subjects) load the experiment pages which then communicate via the router by sending messages over web socket connections.

# Developing an Experiment

To add a new experiment, go to the admin portal and click on 'experiments'. Then follow the steps below:  

1. Click 'Add experiment' in the top right  
2. Select an 'experimenter' and a name for the experiment.  
3. Save the experiment by pressing ctrl+S  

This will create a blank experiment. It can be edited using the text areas provided, otherwise an existing experiment, such as one of the example experiments on the website, can be uploaded.

## Example Experiments
The easiest way to build an experiment is to start with one of the example experiments from the Redwood website which can be found at [[http://redwoodadmin.github.io/RedwoodFramework/]]. Clicking one of the experiment links will download a zip file including a .json file and a .csv file. The .json file contains the code for the experiment and can be uploaded via the Django admin portal. In the admin portal, open an existing experiment and click 'choose file' from the row of buttons at the top the page. Select the .json file and click 'Upload Experiment'.

You can now add a session to the experiment so that it can be run. At the bottom of the page click 'add session' and then save. This will result in a 'open session in browser' link being displayed. Clicking this link should open the experiment admin page. The first thing to do next is upload the example config.csv file. Under 'config' on the admin page, click upload file and select the .csv file. Subjects can now be added by opening browser pages to the url http://_\<server-name\>_/session/_\<session-id\>_/subject/_\<subject-id\>_ where subject_id is any positive integer.

## Development Environment

The Django application provides editing boxes where experiment code can be edited directly. This is manageable for small simple experiments however it is inefficient and error-prone when developing anything slightly more complicated. There two alternatives to this.

### Copy paste
A more user-friendly text editor can be used to develop javascript and html and then copy and paste the code into the text boxes on the experiment Django page. This is still fairly inefficient, however.

### Direct server access
If direct access to editing server files is available, the experiment can be changed to include files directly from the server during development. Editing and saving the files in an IDE/text editor, will then update the experiment without the need for copy paste.

## Framework
The Redwood JavaScript framework is based on AngularJS which is well suited to the dynamic needs of experiment pages. It allows all of the display logic to be written in html and angular directives leaving only experiment logic in the controller. The controller is where all experiment state and experiment ‘rules’ should be defined and should not contain any code that directly manipulates the DOM (ie, should not contain any jQuery that modifies the html). Most jQuery can be avoided by simply using angular directives in the html and when jQuery is required it should only be used in directives.

The first function in your experiment that will be called by the framework is that passed to rs.on_load. This is where experiment initialization should take place. At this point the page has loaded and all required variables are available such as rs.config, rs.subjects, etc.

## Gotchas
### Timeouts
the only timeout function that should be called from an experiment is rs.timeout. Calling either the native JavaScript timeout or the angular $timeout functions will potentially cause issues especially if a subject page is refreshed as these timeouts cannot be controlled by the redwood framework.
### User input

State changes: in order to keep an experiment from breaking on page refreshes, all user input should be handled using redwood messages. So, when the user clicks a button for instance, no state change should take place immediately. Instead, a message should be sent using rs.trigger or rs.send, and then only when that message is received should any state change take place.

Double-input: It is often necessary to prevent the user from submitting an input twice, before the first one has been processed. A general pattern to prevent this could be: disable the input when the user clicks on it (before sending the message), and then enable it again after processing the message.

# Create a New Experiment
* In Google Chrome, navigate to http://localhost/admin/expecon/experiment/ to open the _Select experiment to change_ page and click _Add experiment_
* Select and experimenter (usually this will be _admin_) and enter a name for the experiment.
* Click save at the bottom right of the page.

# Modify an Experiment
* Open the _Change Experiment_ page by clicking on the experiment in the _Select experiment to change_ page
* The experiment can be modified by editing the code in the text boxes on the _Change Experiment_ page. During experiment development, it is recommended to use a separate text editor and copy and paste the code into the required text boxes.
* An existing experiment, such as one of the example experiments on the [project website](http://redwoodadmin.github.io/RedwoodFramework/), can be uploaded by clicking _Choose File_, selecting the .json file, and then clicking _Upload Experiment_.

# Run an Experiment
* On the _Change Experiment_ page, scroll down to _Sessions_ and check that at least one session exists. If not, click _Add another Session_ and then click save or press ctrl+s. Note the session ID number.
* Click _View on site_ to open the admin page for this experiment.
* Select a configuration file to use for the experiment. Configuration files are specific to each experiment and and example configuration file is provided with each example experiment.
* Click _Reset Session_
* From different browser tabs/windows or from different client machines, navigate to http://localhost/session/<sessionId>/subject/<subjectId> to open each of the subject pages.
  * sessionId: the session ID number displayed under _Sessions_ on the _Change Experiment_ page.
  * subjectId: a different number for each subject (usually starting at 1 and increasing incrementally)
* On the admin page, click _Start Session_

# Next Steps
[[Example Walk-through|Discrete Matrix Walkthrough]]