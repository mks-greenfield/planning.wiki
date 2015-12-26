###What is it?

- Virtual server (aka instance) in the cloud, specifically Amazon's cloud.
- Instances are created from Amazon Machine Images (AMI). The machine images are like templates that are configured with an operating system and other software, which determine the user’s operating environment. 
- This guide uses an Amazon Linux AMI, a Linux image maintained by Amazon Web Services.

###Benefits of using EC2:

- Gives you practice developing on a remote server.
- If your cron job needs access to the internet and your computer turns off/loses its internet connection, you have a guaranteed server that can run your job.
- If you haven't signed up for AWS services before, you can get a free year of EC2.
- Running a cron job in Heroku is not free by default.
- If your job needs access to the internet and your computer turns off/loses its internet connection, you have a guaranteed server that can run your job.

### Set up

- Getting started with EC2 instances: http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html
  - Create an IAM User and Group
  - Create a Key/Pair
  - Create a Virtual Private Cloud (VPC)
  - Create a Security Group
- Connect via SSH client: 
  `ssh -i "psoshnin-us-west-oregon-key-pair-0.pem" ec2-user@52.34.125.202`

### Configure EC2 instance for Node

- Update the Amazon system: `cd /home/ec2-user/`, `sudo yum update`
- Install GCC++ and Make: `sudo yum install gcc-c++ make`
- Install openssl-dev: `sudo yum install openssl-devel`
- Install git: `sudo yum install git`
- Download latest version of Node.js: `git clone git://github.com/joyent/node.git`
- Switch to node folder. `cd node`
- Switch to current stable version: `git checkout v0.12.2`
- Run following in order: `./configure`, `make`, `sudo make install`. This process takes ~10-15 min.

### Configure EC2 instance for NPM

- We need to add the path where NPM modules should get installed. 
  - `sudo su`
  - `nano /etc/sudoers`
  - Find this line: `Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin`
  - Change it to this line: `Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/usr/local/bin`
- Clone NPM: `git clone https://github.com/isaacs/npm.git`
- Install NPM: `cd npm`, `sudo make install` (may take a few minutes)

### Editing your files locally: Sublime + SFTP

- Map your local folder to a remote folder on EC2 using Sublime SFTP: https://wbond.net/sublime_packages/sftp
- After installing SFTP, Right click on your Sublime side bar and select `SFTP/FTP -> Add remote mapping`.
- It should create a `sftp-config.json` file in your root folder. Add it to your `.gitignore`. Here's what I added to the config:

```
    "host": "52.34.125.202",
    "user": "ec2-user",
    "sftp_flags": ["-o IdentityFile=/Users/psoshnin/Desktop/ec2/psoshnin-us-west-oregon-key-pair-0.pem"],
    "remote_path": "/home/ec2-user/cron-job/"
```

### Resources

- https://codeforgeek.com/2015/05/setup-node-development-environment-amazon-ec2/

