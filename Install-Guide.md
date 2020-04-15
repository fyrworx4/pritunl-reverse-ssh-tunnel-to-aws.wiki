# Install Guide
## Requirements

I’m using Ubuntu 18.04 to perform all of these steps.
Make sure your system is upgraded:

`sudo apt update && sudo apt upgrade`

## Installing Pritunl

Add the Pritunl repository:

`echo "deb http://repo.pritunl.com/stable/apt bionic main" | sudo tee /etc/apt/sources.list.d/pritunl.list`

Add the MongoDB repository:

`sudo nano /etc/apt/sources.list.d/mongodb-org-4.0.list`

Paste the following line into the Nano editor:

`deb https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.0 multiverse`

Save the file by pressing Ctrl+X and then press Y to confirm. Now you want to add the public keys for the Pritunl and MongoDB repositories:

`apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv 9DA31620334BD75D9DCB49F368818C72E52529D4`

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv 7568D9BB55FF9E5287D586017AE645C0CF8E292A`

`sudo apt update`