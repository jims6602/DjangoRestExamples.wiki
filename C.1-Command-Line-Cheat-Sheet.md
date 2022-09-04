# Git Bash  

### Change Directory
Go to project Directory:  
`$ cd /c/Users/john_/OneDrive/Documents/GitHub/profiles-rest-api`  

Go to Home Directory:  
`$ cd ~`  

### Run Python file in the virtual machine  

`vagrant@ubuntu-xenial:/vagrant$ python hello_world.py  `  
`Hello World!`

# Vagrant  
Useful commands for managing your Vagrant box.

### Create a Vagrant File (Section 4: 7. Creating a Vagrantfile)
`$ vagrant init`  
### Destroy Vagrant Box  
`$ vagrant destroy `  
### Start Vagrant (Section 4: 9. Running and connecting to our dev server)  
* Must be in the **_profile-rest-api_** folder  
* Must have **_Vagrantfile_** in that folder which created with the _**vagrant init**_ command
  
`$ vagrant up`  

### Shutdown Vagrant Box
`$ vagrant halt`  
### Restart Vagrant Box
`$ vagrant reload`  
### Connect to Vagrant Box (Section 4: 9. Running and connecting to our dev server)
* You are remoting into your Virtual Machine  
* Your prompt in your command line will change to **_vagrant@ubuntu-xenial:~$_**
* The home directory is vagrant so do _**cd /vagrant**_ to go in the home directory
* Do _**ls**_ to list all file in the home directory. You will see all the file which is on the local machine in the
_**profiles_rest_api**_ directory  

`$ vagrant ssh`  

# Virtual Environments  
To manage the Virtual Environments you must be connected to the Vagrant box.

### Create Virtual Environment (5.11. Create Python Virtual Environment)

`mkvirtualenv <env name>  --python=python3 ` 

`vagrant@ubuntu-xenial:~$ mkvirtualenv profiles_api --python==python3    `   
`(profiles_api) vagrant@ubuntu-xenial:~$  `  

### Remove Virtual Environment
`rmvirtualenv <env-name>`  
### Switch to Virtual Environment (5.11. Create Python Virtual Environment)
`workon <env-name>`  

`vagrant@ubuntu-xenial:~$ workon profiles_api`  
`(profiles_api) vagrant@ubuntu-xenial:~$ `  

### Switch Off Virtual Environment (5.11. Create Python Virtual Environment)
`deactivate`  

`(profiles_api) vagrant@ubuntu-xenial:~$ deactivate`  
`vagrant@ubuntu-xenial:~$ `

# Python PIP  
Here are some useful commands for working with the PIP Python Package Manager.
Ensure you are connected to the Vagrant box and working on a Virtual Environment.

### Installing Packages (5.12. Install required Python packages)  
`pip install <package-name>`  

`(profiles_api) vagrant@ubuntu-xenial:~$ pip install django==1.11`  
`(profiles_api) vagrant@ubuntu-xenial:~$ pip install djangorestframework==3.6.2`  

### Saving Packages (5.15. Saving our requirements)  
* This command moves a list package that was installed with pip to _**requirement.txt**_  

`pip freeze > <destination/requirements.txt>`  

`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src$ cd /vagrant`  
`(profiles_api) vagrant@ubuntu-xenial:/vagrant$ pip freeze`  
`Django==1.11`  
`djangorestframework==3.6.2`  
`pytz==2018.5`  
`(profiles_api) vagrant@ubuntu-xenial:/vagrant$ pip freeze > requirements.txt`  

### Installing from Requirements File
`pip install -r <source/requirements.txt>`  
### Removing Packages
`pip uninstall <package-name>`  
### Updating Packages
`pip install --upgrade <package-name>`  

# Django Admin CLI  
Ensure that you are working on the virtual environment and then Django python package is
installed.

### Create Django Project (5.13. Create a new Django project & app)
`django-admin.py startproject <project_name>`  

`(profiles_api) vagrant@ubuntu-xenial:~$ cd /vagrant/src`  
`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src$ django-admin.py startproject profiles_project`   

# Django Management CLI  
Ensure you are working on the Virtual environment, Django is installed and you are switched to
the root of your Django project (where the manage.py file is).
### Create Django App (5.13. Create a new Django project & app)
`python manage.py startapp <app_name>`  

`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_projects$ python manage.py startapp profiles_api`  

### Web Server  (5.16. Test and commit our changes)

`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$ python manage.py runserver 0.0.0.0:8080`  

### Create Django Migrations (6.21. Create migrations and sync DB)

`python manage.py makemigrations`  

`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$ python manage.py makemigrations`

### Run Django Migrations (6.21. Create migrations and sync DB)

`python manage.py migrate`  

`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$ python manage.py migrate`

### Create Django Superuser (7.22. Creating a superuser)
`python manage.py createsuperuser` 
 
`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$ python manage.py createsuperuser`  
`Email: jjjims6602@gmail.com`  
`Name: John jims6602`  
`Password:Awesome1`  
`Password (again):Awesome1`  
`Superuser created successfully.`  
`(profiles_api) vagrant@ubuntu-xenial:/vagrant/src/profiles_project$`  

### Resetting Superuser Password
`python manage.py changepassword <email>`  


# Git  
Use Git from your local machine (don’t run from the Vagrant box).

### Initialize Repository
`$ git init`  
### Add Files to Git
`$ git add .`  
### Commit new File
`$ git commit -am “<commit message>”`  
### View Previous Commits
`$ git log`  
### Checkout Previous Commit
`$ git checkout <commit-id>`  
### Switch back to main
`$ git checkout main`  
