## Install Git Credential Manager:

https://github.com/GitCredentialManager/git-credential-manager/blob/main/README.md

## Creating Personal Access token:

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token

## Cloning HTTPS URLS: 

https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls

## Making changes to existing models.py:

Step 1: Delete the db.sqlite3 file.

Step 2: $ python manage.py migrate

Step 3: $ python manage.py makemigrations

Step 4: Create the superuser using $ python manage.py createsuperuser

new db.sqlite3 will generate automatically


## Using EC2 : 



###  VNC is already installed on EC2 instance so skip to setup on local machine:

 Follow from " Connect to the GUI using VNC " in page -  https://aws.amazon.com/premiumsupport/knowledge-center/ec2-linux-2-install-gui/

 When asked for the VNC server hostname, enter localhost:1 

 Password for VNC: shared personally 

 .pem file shared personally

 Current Public DNS : ec2-user@ec2-34-212-83-139.us-west-2.compute.amazonaws.com
  

