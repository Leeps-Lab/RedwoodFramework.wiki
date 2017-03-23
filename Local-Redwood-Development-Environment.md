It is often helpful to run Redwood locally for development and testing. 

1. Download and install [Virtualbox](https://www.virtualbox.org/wiki/Downloads), for running virtual machines
2. Download and install [Vagrant](https://www.vagrantup.com/downloads.html), for managing virtual machines
3. Download and unzip the redwood vagrant files ([here is version 2.2 from September 2016](https://drive.google.com/file/d/0BzX75H6-DbXHN0ZUM2hNbjR4X1U/view?usp=sharing)).
4. Using the command line/shell, navigate to the unzipped redwood vagrant files directory (`\redwood-2.2-ubuntu-14.04\2.2`) and then run `vagrant up`.
5. Follow the installation instructions provided by your terminal. This will install a virtual machine with an isolated instance of redwood running on it.
6. You can shut down the virtual machine using `vagrant halt`.
7. You can start the virtual machine again using `vagrant up`.
8. To add an experiment, clone the experiment repository to /www/redwood/static/experiments, then create a new experiment in the admin interface and upload the manifest.json file included in the experiment repository.

Once the virtual machine is running, the site can be accessed locally at `192.168.33.10/admin`.

## Notes

* You can log into your virtual machine vis ssh. Via vagrant (`vagrant ssh`), or your preferred terminal (`ssh vagrant@127.0.0.1:2222`, usr/pwd vagrant/vagrant). 
- It might be needed to run two extra command to finish setup. The first command will set collect all of the "static" files that are used by redwood. This is important for providing proper css files to the website so on. Ssh into local machine and cd into var/www/redwood and run `python manage.py collectstatic`. 
* Next, you may also need to set up user authentication in order to log in once you visit 192.168.33.10/admin. To do this, run `python manage.py createsuperuser` in var/www/redwood/ and then follow the prompts to set up a user.
* You may need to start the redwood router every time you start the virtual machine. You can do this by SSHing `sudo start redwood-router`.
* Some links may lead to example.com. You can fix this by editing the Sites from the admin interface and changing example.com to 192.168.33.10 (or whatever hostname you are using).
* The command `vagrant destroy` is distinct from `halt`, it  "*stops the running machine Vagrant is managing and destroys all resources that were created during the machine creation process. After running this command, your computer should be left at a clean state, as if you never created the guest machine in the first place*". Helpful for resetting your environment. 

## Gotchas

- On first vagrant up, do you get into what looks like an infinite loop? If yes, then stop the loop with ctrl+c , and do vagrant up.
- If on first vagrant up,  `http://192.168.33.10/admin/` leads you to a 404 apache error, run vagrant halt + vagrant up.  
- After ssh'ing into the vagrant vm, some report trouble accessing the file directory, pro-tip on this  
	`cd ../..`  
	`pwd`  
	`ls`
- "view on site" links to example.com. You need to go to django's admin interface >> Sites >> and change the default site from example.com to your url. 
