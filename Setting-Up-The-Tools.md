# TMLP Statistics Web Application

**Table Of Contents**

* [Installing/Setup](#installing)
* [Code Walkthrough](https://github.com/pdarg/tmlpstats/wiki/Walkthrough)


## Installing:
This repo includes a Vagrant configuration to make development easier. These instructions are written for OSX/Linux, and Hyper-V in Windows 8.1, Windows Server 2012 R2 or later. Please read all of these instructions first.

## For OSX/Linux

### Clone Repo
```
$ cd ~/dev
$ git clone https://github.com/tmlpstats/tmlpstats
```

### Download and install Vagrant
Vagrant uses VirtualBox to run its virtual machines. Download and install VirtualBox:
`https://www.virtualbox.org/`

After installing VirtualBox, download and install vagrant:
`https://www.vagrantup.com/`

### Start Your dev VM
Now that vagrant is installed, from the command line, change directory into the git repo you cloned earlier and run vagrant up.
```
$ cd ~/dev/tmlpstats
$ vagrant up
```

## For Hyper-V in Windows

### Clone Repo
```
C:> cd dev
C:> git clone https://github.com/tmlpstats/tmlpstats
```

### Enable Hyper-V

Vagrant uses Hyper-V to run its virtual machines. Make sure Hyper-V is enabled in Windows, and Hyper-V Manager is installed. This can be done through Windows Control Panel -> Programs and Features -> Turn Windows features on or off -> Hyper-V. Note: when Hyper-V is enabled, all other virtual boxes, such as VirtualBox, will be unable to run.

Create a network Virtual Switch on Hyper-V. Open Hyper-V Manager, go to Action -> Virtual Switch Manager. Create a virtual network switch using "External" type, on the internet connection of the host machine.

### Download and install Vagrant

After setting up Hyper-V, download and install vagrant:
`https://www.vagrantup.com/`

### Start Your dev VM
Now that vagrant is installed, from the command line, change directory into the git repo you cloned earlier and run vagrant up.
```
C:> cd dev\tmlpstats
C:> vagrant up
```

## For All Virtual Platforms (examples given in Linux)
Wait for the scripts to complete. This will take a while the first time since Vagrant has to download the base image. The scripts will download and install all of the packages needed to run the TMLP Stats project locally.

If you need to see paths or default passwords, check inside the `ansible/playbook.yml`.

Your VM should now be ready to go.

You can add an entry to your hosts file for ease of testing:  
For OSX/Linux:
```
$ echo '192.168.56.102  vagrant.tmlpstats.com' | sudo tee -a /etc/hosts"
```
For Hyper-V:  
Edit `C:\Windows\System32\drivers\etc\hosts` and add a line, where "xxx" is the IP of the guest machine, such as 192.168.56.102, displayed when running `vagrant up`:
```
xxx.xxx.xxx.xxx	vagrant.tmlpstats.com
```

## For All Platforms (using Linux as an example)

View the application in your browser. Visit: `http://vagrant.tmlpstats.com/`

If you see a web page with a message about setting your hosts file, double check that there is an entry for the vagrant.tmlpstats.com domain.

### Setup for Database Seeding
If you have an export of the database, the provisioning will import the database for you. Grab the latest dev export and copy the file
to `~/dev/tmlpstats/export/tmlpstats_vagrant_export.sql`.

You can also snap the database after provisioning using the mysql import:
```
$ vagrant ssh
<inside vagrant VM>
$ mysql -u root vagrant_dev_tmlpstats < /vagrant/export/tmlpstats_vagrant_export.sql
```

Provisioning should setup a default admin account so you can login if you don't already have an account setup. You can
also run this after provisioning using Laravel's artisan migrate command:
```
$ vagrant ssh
<inside vagrant VM>
$ cd /vagrant/src
$ php artisan db:seed --class=DefaultAdminSeeder
```

See the DefaultAdminSeeder source code for the credentials.

### Installing Dependencies
The web application uses a bunch of third-party libraries. The vagrant box provisioner will install them all for you, but
if you ever need to install them manually, you can use the following
```
$ vagrant ssh
<inside vagrant VM>
$ cd /vagrant/src
$ composer install
$ npm install
$ bower install
```

- Composer is a php package manager and will install all of the php dependancies.
- NPM is the node.js package manager. It just installs bower.
- Bower is the package manager for our third-party javscript and css.

You can run these in the vagrant box, or on your local machine in the src directory. Just make sure you have the right versions
of php, composer and nodejs installed if you do it locally.

Sometimes ```composer install``` will fail or not complete, asking for an oauth token. Github has rate-limiting for
unauthenticated cloning. You can get around this by going to your github account settings and generating a new "Personal
access token" for your laptop. Re run ```composer install``` and paste the token when asked. 

### Next Steps

 * [Code Walkthrough](https://github.com/pdarg/tmlpstats/wiki/Walkthrough)
