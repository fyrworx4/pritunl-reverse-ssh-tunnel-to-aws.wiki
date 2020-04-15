## Table of Contents
* Requirements
* Installing Pritunl
* Configuring an Instance on AWS
* Configuring Elastic IPs
* Configuring Pritunl
* Configuring AWS Security Group
* Configuring SSH Server on AWS
* Creating Reverse SSH Tunnel from VPN Server to AWS Instance
* Connecting to the VPN Server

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

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-1-1024x474.png)

You will be linked to the Launch Instance Wizard. First, select Ubuntu 18.04 (free tier eligible).

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-15.png)

Keep clicking next until you reach Step 6: Configure Security Group. Security Groups in AWS are firewall rules for instances. Each new instance automatically generates a new security group. We’ll be revisiting our security group for our instance that we’re going to make, so I’m going to rename the security group.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-16.png)

Keep clicking next until you get a window prompting you to create or make a new key pair. **This is important.** We will be using SSH to access our AWS instance so we will create a new key pair.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-17.png)

Enter in a name for your key pair, download it, and then you should be able to launch your instance.

## Configuring Elastic IPs

In AWS, every time an instance is restarted, a new IP address is allocated to that instance. We don’t want that to happen, so we must configure Elastic IPs on our instance so that the IP address doesn’t change after a reset.

Go to the panel on the left and scroll until you see “Network & Security”, and select Elastic IPs.

Click on “Allocate Elastic IP address” on the top right, make sure that “Amazon’s pool of IPv4 addresses” is selected, and then select “Allocate”.

You should see a green banner on the top of your page saying that you’ve successfully allocated an elastic IP address. On the far right of that green banner, click on “Associate this Elastic IP address.”

Select your newly created instance, and click on “Associate”. You should see your elastic IP on your instance in the control panel.

## Configuring Pritunl

Back to Pritunl! Now that we have our AWS instance set up, we can now configure our Pritunl server. 
Go to your web browser on the Ubuntu 18.04 machine and enter in “localhost” as the URL. You may get a warning for a potential security risk, just accept the risk and continue. You should see this:

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-18.png)

Go to your terminal and enter in this command:

`sudo pritunl setup-key`

You should get some hex output. Copy this output and paste it into the field.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-19.png)

If you encounter another security risk warning, go ahead and accept the risk and continue anyways. You will then be prompted to enter in a username and password. Enter this command to retrieve the credentials:

`sudo pritunl default-password`

Enter in the username and password from the output. Afterwards you’ll see this:

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-20.png)

Enter in your preferred password of choice, and replace your public address with the Elastic IP address of your AWS instance.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-21.png)

Click save. In order to create a VPN server on Pritunl you first need to create an organization, and then add users into that organization. Go to the “Users” panel on the top left and click on “Add Organization”. Then enter any name of your choice.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-22.png)

Then click on “Add User”, and enter any details of your choice.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-23.png)

Adding in a PIN is optional for better security but for the purposes of this guide I’ll skip it. Click “Add” when finished.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-24.png)

You should see that the user you’ve created is part of the organization. In my case the user “JohnDoe” belongs to the organization “vpn-server”. With these you can now add a server.

Click on the “Servers” tab on the top left. Click on “Add Server”, and select the “Advanced” option on the top right of the menu. Enter any name you choose, switch the protocol from UDP to TCP, and checkmark “Allow Multiple Devices”. We are using TCP because we will create a reverse SSH tunnel to connect the server to the AWS box.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-25.png)

Remember what port is being used for the server. Each time you create a server on Pritunl, a random port is being used. You can change the port if you would like (as long as its above 1024) but I’m leaving it as it is.

Click “Add”, then “Attack Organization” on the top right. You should automatically see your organization being selected, and click “Attach” to finish the process.

Finally, start the VPN server.

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-26.png)

## Configuring AWS Security Group

Now that we know our port that the VPN server is listening to, we must open that up on the AWS instance. We do this through configuring Security Groups.

Go back to your AWS Management Console, go to the panel on the left, scroll down to “Network & Security”, and select “Security Groups”. You can either make a new group but I’m going to use the one that was generated when I created my AWS machine.

Once you’re in the page to edit your Security Group, click on “Edit inbound rules”. Then add a new rule for Custom TCP, and enter in your port number from the VPN server:

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-27-1024x258.png)

Save the rules, go back to your instance, and make sure that your instance is using that Security Group by selecting your instance, clicking Actions > Networking > Change Security Groups. Select the Security Group you want to assign to that instance, and then select “Assign Security Groups”.

## Configuring SSH Server on AWS

Now it’s time to SSH into the AWS instance. Using your favorite terminal SSH into your AWS machine through its Elastic IP, and make sure that you’re using the SSH key as well.

Once you’re SSH’d into your AWS machine, you want to edit the sshd_config file to set GatewayPorts to yes and to allow tunneling. In order to do so, do the following:

`sudo nano /etc/ssh/sshd_config`

Scroll near the bottom, uncomment GatewayPorts and set it to “yes”:

`GatewayPorts yes`

In the same section, uncomment PermitTunnel and set it to “yes”:

`PermitTunnel yes`

Hit Ctrl+X to save, Y to confirm, and Enter to exit the nano editor. Next, type in the command to restart the SSH server:

`sudo systemctl restart sshd`

## Creating Reverse SSH Tunnel from VPN Server to AWS Instance

On the Ubuntu machine where Pritunl is installed, you would want to make a reverse SSH connection to the AWS instance. However, since we’ve set up SSH keys on AWS, we would need to download them onto our Ubuntu machine. You can do this anyway you like, such as through SCP, but I’m going to upload my file to file.io and download it on the Ubuntu machine.

On Linux, usually SSH keys are stored in the .ssh folder within the home directory, but you can use SSH keys anywhere on the system. I’ll create a .ssh folder since my Ubuntu machine didn’t come with it.

`mkdir .ssh`

And since I downloaded the file from file.io, it will be downloaded to the Downloads folder. I’ll move the SSH key from the Downloads folder to the .ssh folder:

`mv Downloads/aws-key.pem .ssh/aws-key.pem`

Now that you have the SSH key installed, it’s time to set up the reverse SHH tunnel. Keep in mind that you’ll have to use the Elastic IP of your AWS machine.

`sudo ssh -i .ssh/aws-key.pem -fN -R 17129:0.0.0.0:17129 ubuntu@<YOUR ELASTIC IP>`

Here are what the flags mean:

* -i: Identifies the private key to use for the SSH connection.
* -f: Requests SSH to go to background.
* -N: Do not execute remote commands.
* -R: Specifies that the given port on the remote host (AWS) will be forwarded to the port on the local host (Ubuntu).

In other words, this reverse SSH connection will cause any connecting with destination port 17129 going into the AWS box to be forwarded to the Ubuntu machine on port 17129. Since our Pritunl box is listening on 17129, this will allow VPN connections going into the AWS box to connect to our own VPN server.

On the AWS machine, confirm that it is listening to 0.0.0.0:17129 by entering in this command:

`netstat -tulpn`

If you see that it’s listening for that port, then the reverse SSH tunnel is working.

## Connecting to the VPN Server

Now it is time to test our VPN connection! First make sure that you have OpenVPN installed on your computer. I’m using the OpenVPN community version which is linked here:

[https://openvpn.net/community-downloads/](https://openvpn.net/community-downloads/)

Once you’ve installed OpenVPN on your own machine, head back to your Ubuntu box. On the Pritunl management interface, go to “Users” and download the OpenVPN configuration file from the user:

![](https://tsnguyen.com/wp-content/uploads/2020/04/image-28.png)

The config file will be inside a .tar package. Download it, save it, and transfer it to your computer. Again, I’m using file.io to transfer that file to my computer.

Once you have it downloaded, extract the .ovpn file (your config file) to any location of your choosing. Right click the OpenVPN icon in the right side of your taskbar, import the file, and then connect to the VPN. You should see a window showing the status of the connection, and if it closes automatically, you should get a notification that you’ve successfully connected to the VPN.