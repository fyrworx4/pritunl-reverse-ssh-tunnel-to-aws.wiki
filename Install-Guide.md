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

## Configuring an Instance on AWS

Create an account or log into AWS Management Console. After logging in, click "Launch a Virtual Machine" under "Build a Soluion".

You will be linked to the Launch Instance Wizard. First, select Ubuntu 18.04 (free tier eligible).

Keep clicking next until you reach Step 6: Configure Security Group. Security Groups in AWS are firewall rules for instances. Each new instance automatically generates a new security group. We’ll be revisiting our security group for our instance that we’re going to make, so I’m going to rename the security group.

Keep clicking next until you get a window prompting you to create or make a new key pair. This is important. We will be using SSH to access our AWS instance so we will create a new key pair.

Enter in a name for your key pair, download it, and then you should be able to launch your instance.

## Configuring Elastic IPs

In AWS, every time an instance is restarted, a new IP address is allocated to that instance. We don’t want that to happen, so we must configure Elastic IPs on our instance so that the IP address doesn’t change after a reset.

Go to the panel on the left and scroll until you see “Network & Security”, and select Elastic IPs.

Click on “Allocate Elastic IP address” on the top right, make sure that “Amazon’s pool of IPv4 addresses” is selected, and then select “Allocate”.

You should see a green banner on the top of your page saying that you’ve successfully allocated an elastic IP address. On the far right of that green banner, click on “Associate this Elastic IP address.”

Select your newly created instance, and click on “Associate”. You should see your elastic IP on your instance in the control panel.

## Configuring Pritunl

Back to Pritunl! Now that we have our AWS instance set up, we can now configure our Pritunl server.

Go to your web browser on the Ubuntu 18.04 machine and enter in “localhost” as the URL. You may get a warning for a potential security risk, just accept the risk and continue.

You should see this:

Go to your terminal and enter in this command:

`sudo pritunl setup-key`

You should get some hex output. Copy this output and paste it into the field. If you encounter another security risk warning, go ahead and accept the risk and continue anyways. You will then be prompted to enter in a username and password. Enter this command to retrieve the credentials:

`sudo pritunl default-password`

Enter in the username and password from the output.

Afterwards you’ll see this:

Enter in your preferred password of choice, and replace your public address with the Elastic IP address of your AWS instance.

Click save. In order to create a VPN server on Pritunl you first need to create an organization, and then add users into that organization. Go to the “Users” panel on the top left and click on “Add Organization”. Then enter any name of your choice.

Then click on “Add User”, and enter any details of your choice.

Adding in a PIN is optional for better security but for the purposes of this guide I’ll skip it. Click “Add” when finished. You should see that the user you’ve created is part of the organization. In my case the user “JohnDoe” belongs to the organization “vpn-server”. With these you can now add a server.

Click on the “Servers” tab on the top left. Click on “Add Server”, and select the “Advanced” option on the top right of the menu. Enter any name you choose, switch the protocol from UDP to TCP, and checkmark “Allow Multiple Devices”. We are using TCP because we will create a reverse SSH tunnel to connect the server to the AWS box.

Remember what port is being used for the server. Each time you create a server on Pritunl, a random port is being used. You can change the port if you would like (as long as its above 1024) but I’m leaving it as it is.

Click “Add”, then “Attack Organization” on the top right. You should automatically see your organization being selected, and click “Attach” to finish the process.

Finally, start the VPN server.