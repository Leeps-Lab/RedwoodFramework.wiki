# Installation
First, redwood needs to be installed on a server. The server can be either a physical machine or a virtual machine. Redwood has been developed and tested on Windows 7 and Ubuntu Linux although other flavors of Windows and Linux should also work with a possibly modified setup procedure. The installation instructions can be found at these links for [[Windows|Windows Server Setup]] and [[Ubuntu|Ubuntu Server Setup]].

For the remainder of this guide we will assume that redwood has been installed on a server named _myserver.university.edu_

# Framework Structure
Redwood consists of three main components: 

1. Django web application  
All pages are served by a Django web application. The admin portal of this application is where experiments can be created and edited.  
URL to admin portal: `http://myserver.university.edu/admin/`

2. Experiment pages  
These are the pages that are created for a particular experiment, including the admin and subject pages.  
URL to admin page: `http://myserver.university.edu/session/<session-id>/admin`  
URL to subject pages: `http://myserver.university.edu/session/<session-id>/subject/<subject-id>`

3. Router  
This is a standalone application that transfers messages between clients during a running experiment.
During a running experiment, the client browsers (admin and subjects) load the experiment pages which then communicate via the router by sending messages over web socket connections.

# Developing an Experiment

## Add a new experiment

To add a new experiment, go to the admin portal and click on 'experiments'. Then follow the steps below:  

1. Click 'Add experiment' in the top right  
2. Select an 'experimenter' and a name for the experiment.  
3. Save the experiment by pressing ctrl+S  

This will create a blank experiment. It can be edited using the text areas provided, otherwise an existing experiment, such as one of the example experiments on the website, can be uploaded.

## Upload Example Experiments
The easiest way to build an experiment is to start with one of the example experiments from the Redwood website which can be found at [[http://redwoodadmin.github.io/RedwoodFramework/]]. Clicking one of the experiment links will download a zip file including a .json file and a .csv file. The .json file contains the code for the experiment and can be uploaded via the Django admin portal. In the admin portal, open an existing experiment and click 'choose file' from the row of buttons at the top the page. Select the .json file and click 'Upload Experiment'.
NOTE: At this stage the upload process only works on an existing, saved experiment.

## Run the experiment
You can now add a session to the experiment so that it can be run. At the bottom of the page click 'Add another session' and then save (ctrl+s). This will result in a 'View on site' link being displayed. Clicking this link should open the experiment admin page. The admin page is where the experimenter controls the experiment. The page provides buttons to start, pause, and reset the experiment and a table showing all connected subjects. It also allows a configuration file to be uploaded.

All example experiments are bundled with a default configuration file. The first thing to do next is upload the example config.csv file. Under 'config' on the admin page, click upload file and select the .csv file. Subjects can now be added by opening browser pages to the url `http://myserver.university.edu/session/<session-id>/subject/<subject-id>` where `<subject_id>` should be replaced with any positive integer unique to each subject. Once the required subjects have been added, the experiment can be started on the admin page by clicking _Start Session_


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
### Timers

**WARNING!!!**  
JavaScript's native timer functions, `setTimeout` and `setInterval`, should not be used in redwood experiments and neither should AngularJS's $timeout provider or any other timer functions from libraries such as jQuery. Using any of these timers will likely cause issues especially if a subject page is refreshed as they cannot be controlled by the redwood framework. Redwood provides its own timeout function, `rs.timeout`, that can be used instead. It also provides a syncrhonizedStopWatch service which can be used in particular cases. Please read the page on timers for more details.
### User input

State changes: in order to keep an experiment from breaking on page refreshes, all user input should be handled using redwood messages. So, when the user clicks a button for instance, no state change should take place immediately. Instead, a message should be sent using rs.trigger or rs.send, and then only when that message is received should any state change take place.

Double-input: It is often necessary to prevent the user from submitting an input twice, before the first one has been processed. A general pattern to prevent this could be: disable the input when the user clicks on it (before sending the message), and then enable it again after processing the message.

# Next Steps
[[Example Walk-through|Discrete Matrix Walkthrough]]