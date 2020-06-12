## Guided Installation

This page will help beginners to install and run myDrive, this guide will run myDrive using Docker, view the other guides to get myDrive running on a local machine or a Droplet. 

1. [Installing Docker](https://github.com/subnub/myDrive/wiki/Guided-Installation-Setup-(Docker)#1-installing-docker)
2. [Downloading myDrive](https://github.com/subnub/myDrive/wiki/Guided-Installation-Setup-(Docker)#2-downloading-mydrive)
3. [Setup myDrive](https://github.com/subnub/myDrive/wiki/Guided-Installation-Setup-(Docker)#3-setup-mydrive)
4. [Environment Variables](https://github.com/subnub/myDrive/wiki/Guided-Installation-Setup-(Docker)#4-environment-variables)

### 1. Installing Docker
<div>
<img src="https://raw.githubusercontent.com/subnub/myDrive/master/github_images/dockerdownload.png" width="650">
</div>
Users will first need to install the run Docker.

[Docker Download](https://docs.docker.com/get-docker/)

### 2. Downloading myDrive
<div>
<img src="https://github.com/subnub/myDrive/blob/master/github_images/gitdownload.png?raw=true" width="650">
</div>
Next, Download myDrive from the main Github page, the easiest way to do this is to select 'Download Zip' from the 'Clone and Download' section. But you can also clone myDrive with the following command. 

`git clone https://github.com/subnub/myDrive.git`

### 3. Setup myDrive
<div>
<img src="https://github.com/subnub/myDrive/blob/master/github_images/unzip.png?raw=true" width="650">
</div>

Next unzip the file, you should now have the following files, after this open up a terminal in the myDrive directory.
<div>
<space> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/terminal.png?raw=true" width="650">
</div>

### 4. Environment Variables 

Before running myDrive users must create the environment variables file, myDrive comes with a built-in tool to make this much easier, run the following command to start creating the environment variables. 

`npm run setup`

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup1.png?raw=true" width="650">
</div>

The first prompt will ask if you would like to use Docker or not, since this is the guide to run myDrive on Docker you should select 'yes'.

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup15.png?raw=true" width="650">
</div>

Next myDrive will ask if you'd like to include mongoDB with the myDrive image, if you're using a service such as Atlas select 'no', otherwise select 'yes, in this guide we will be selecting 'yes'.

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup3.png?raw=true" width="650">
</div>

Next myDrive will ask if you'd like to use the WebUI to enter the encryption key, the encryption key is used to encrypt all the myDrive data, using the WebUI is recommended since its the most secure, but you can also select no and enter the encryption key now if you'd like.

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup4.png?raw=true" width="650">
</div>

Next myDrive will ask for the clients URL/IP address, this is the IP address of the local machine and the port number, or just the URL if you purchased a domain name. This MUST be a valid URL even if it's just an IP address, and if you're using an IP address you must specify the port number which is 3000 by default, for example if the IP address is '192.168.0.63', you'd use the following format. 

`http://192.168.0.63:3000`

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup5.png?raw=true" width="650">
</div>

Next myDrive will ask what backend you would like to use to store the file chunks, there are 3 options to choose from, Amazon's S3, the Filesystem, and then just MongoDB. We will use the Filesystem in this example, but if you'd like to use Amazon S3 or just MongoDB myDrive will guide you through each step. 

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup6.png?raw=true" width="650">
</div>

Now enter a file path to store the myDrive chunk data in. 

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup7.png?raw=true" width="650">
</div>

Next enter a JWT secret, this is a password used to sign the JWT tokens when logging into accounts, this is different from the encryption token, and this JWT secret can be changed at any time (it was just cause all users to be signed out). 

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup8.png?raw=true" width="650">
</div>

Next myDrive will ask if you have the SSL certificate, this allows data to be encrypted when it's sent over the internet, this is highly recommended if you plan to store sensitive data inside of myDrive, but in this guide we will select 'no' to make things simple. But if you do have the SSL certificate, use the following naming format on the root or the project. 

`certificate.crt, certificate.ca-bundle, And certificate.key`

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup16.png?raw=true" width="650">
</div>

You should get the following message if all the environment variables were created successfully. 