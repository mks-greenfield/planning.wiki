Benefits to using EC2:

- What is it: virtual server in the cloud, specifically Amazon's cloud.
- If you haven't signed up for AWS services before, you can get a free year of EC2.
- Running a cron job in Heroku is not free by default.
- If your job needs access to the internet and your computer turns off/loses its internet connection, you have a guaranteed server that can run your job.

### Set up

- Getting started with EC2 instances: http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html
  - Create an IAM User and Group
  - Create a Key/Pair
  - Create a Virtual Private Cloud (VPC)
  - Create a Security Group
- Connecting via SSH client: 
  `ssh -i "psoshnin-us-west-oregon-key-pair-0.pem" ec2-user@52.34.125.202`

### Configure EC2 instance for Node

- Update the Amazon system: `cd /home/ec2-user/`, `sudo yum update`
- Install GCC++ and Make: 
