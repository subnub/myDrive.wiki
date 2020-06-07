## Guided Installation

This page will help beginners to install and run myDrive, in this guide we will run myDrive on a local machine, view the other guides to get myDrive running on Docker, or on a Droplet. 

### 1. Installing Node.js
<div>
<img src="https://raw.githubusercontent.com/subnub/myDrive/master/github_images/nodedownload.png" width="650">
</div>
Users will first need to install Node.js, this is used to run myDrive, as well as install all of its dependencies. MyDrive works best with Node.js 13+, so I recommend using the latest version instead of the LTS.

[Node.js Download](https://nodejs.org/en/download/current/)

### 2. Installing MongoDB
<div>
<img src="https://github.com/subnub/myDrive/blob/master/github_images/mongodownload.png?raw=true" width="650">
</div>
Users will also need to install MongoDB unless you're using some type of service like Atlas or DocumentDB, MongoDB is used to store all the user, and file metadata information. 

[MongoDB Download](https://www.mongodb.com/try/download/community)

[MongoDB Installation/Setup Guide](https://docs.mongodb.com/guides/server/install/)

### 3. Downloading myDrive
<div>
<img src="https://github.com/subnub/myDrive/blob/master/github_images/gitdownload.png?raw=true" width="650">
</div>
Next, Download myDrive from the main Github page, the easiest way to do this is to select 'Download Zip' from the 'Clone and Download' section. But you can also clone myDrive with the following command. 

`git clone https://github.com/subnub/myDrive.git`

### 4. Setup myDrive
<div>
<img src="https://github.com/subnub/myDrive/blob/master/github_images/unzip.png?raw=true" width="650">
</div>

Next unzip the file, you should now have the following files, after this open up a terminal in the myDrive directory.
<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/terminal.png?raw=true" width="650">
</div>

Now run the following command in order to install all the myDrive dependencies. 
 
`npm install`

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/npm.png?raw=true" width="650">
</div>

If everything is installed correctly, you should get an output similar to this screenshot. 

### 5. Environment Variables 

Before running myDrive users must create the environment variables file, myDrive comes with a built-in tool to make this much easier, run the following command to start creating the environment variables. 

`npm run setup`

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup1.png?raw=true" width="650">
</div>

The first prompt will ask if you would like to use Docker or not, since this is the guide to run myDrive on a local machine you should select 'no' for this prompt. 

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup2.png?raw=true" width="650">
</div>

Next myDrive will ask you for the mongoDB url, if you are running mongoDB on the same local machine use the following url.

`mongodb://127.0.0.1:27017/personal-drive`

Otherwise enter the MongoDB/Atlas URL.

<div> 
<img src="https://github.com/subnub/myDrive/blob/master/github_images/setup3.png?raw=true" width="650">
</div>

Next myDrive will ask if you'd like to use the WebUI to enter the encryption key, the encryption key is used to encrypt all the myDrive data, using the WebUI is recommended since its the most secure, but you can also select no and enter the encryption key now if you'd like. 