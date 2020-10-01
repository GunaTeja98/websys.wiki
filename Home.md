Welcome to the web sys wiki!

Deploy PhotoSite on AWS EC2 with Docker container
Table of Contents
Introduction and Purpose
Project Description
Application Endpoints
Database
File Storage
Ec2 setup
Docker Container
Demonstration of Application working
Things not working
YouTube Tutorial
Special Issue1 What happens when an instance stops running?
Special Issue2 What happens when you reboot an instance?

1. Introduction and Purpose
Project Description
Photosite is a simple photo website application on Ruby on Rails and Sqlite3 for backend database. The application will be hosted in Amazon Ec2 instance using Docker.

Application Endpoints
The website had two URIs:

user/index - Home page which lists all the users in the database
photo/index/:id - Displays all the photos that belongs to a User Id. For each photo it displays who posted the photo , creation time of the photo and all the comments with who posted the comment.

Database
The database contains 3 tables with following relationship:

User : Each User can have many photos and many comments
Photo : Each Photo can belong to one user and has many comments
Comment : Each Comment can belong to one user and one photo
File Storage
The Photosite web app uses Amazon s3 bucket to store the images of its users.

Ec2 setup
Link to Ec2 instance set up

Docker Container
First one line intro on what is a docker image !!
A Docker container image is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings.
We create docker image with Dockerfile and push the image to docker hub.


Step 1: Create Dockerfile

FROM ruby:2.7.0                            #base image 

WORKDIR /usr/src/app                       # working directory inside the container, this is where our code goes into
COPY Gemfile ./                            # this will mount gems to application container
COPY Gemfile.lock ./
RUN bundle install
COPY . .

RUN curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -             # yarn installation steps
RUN echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list
RUN apt-get update -qq && apt-get install -y yarn
RUN yarn install

EXPOSE 3000                               # expose 3000 port
CMD ["rails", "server", "-b", "0.0.0.0"]  #command to run our RoR application
Step 2: Build docker image with cli

 docker image build -t mdeepa/photosite-webapp .
This creates a docker image "mdeepa/photosite-webapp" in local. You can view the docker list of docker images with docker image list

Step 3: Provision a docker container with the image created

 docker run -p 3000:3000 mdeepa/photosite-webapp
You can see a docker container running with the image created in previous step.

Step 4: Push the Docker Image

 docker login
Login to docker hub with your credentials

 docker push mdeepa/photosite-webapp
Push the image into docker hub.The image is a public image and accessible via internet. DockerhubImage.png


2. Demonstration of Application working
Ec2 Instance Configuration
We provision and configure Ec2 instance in AWS console as follows:

Launch instance Ec2-launch
Choose AMI Ec2-AMI
3.Choose instance type Ec2-InstanceType.png
Edit instance configuration settings Ec2-ConfigurationSettings
5.Configure instance security group Ec2-SecurityGroup.png
6.Click on 'Review And Launch'. Create a new key pair. Ec2-KeyPair.png
7.See you running instance Ec2-Running.png
Connect to Ec2 Instance
You can connect to ec2 instance via ssh/putty. Here I am connecting via SHH client.

 ssh -i mani_cs651_amiubuntu_csuebpem.pem ubuntu@54.196.114.235
This command will login to your ec2 instance.
You need to change the permissions of your key and connect to your instance for more details:
Ec2-sshConnect.png
After successful connection
Ec2-machine.png

Install Docker on Ec2 instance
The docker installation steps for ubuntu can be found here
Step 1: Install Docker Engine

 sudo apt-get update
 sudo apt-get install docker-ce docker-ce-cli containerd.io
Step 2: Add User to docker group to run docker commands without sudo

sudo usermod -aG docker ${USER}
Run Photosite application with docker container
Step 1: Pull image from docker hub onto Ec2 instance

 docker pull mdeepa/photosite-webapp
You can see the image list Ec2-ImageList.png

Step 2: Run docker container

 docker run -p 3000:3000 mdeepa/photosite-webapp
Run command creates a container layer over the specified image, and then starts it using the specified command Ec2-Dockerrun.png

Access Photosite application url
The Photosite application url is accessible with our Ec2 instance Public Ipv4 address exposed to port 30000 http://52.22.231.77:3000
user/index
Photosite-home

photo/index/4 Photosite-eg.png

3. Things not working
Everything seems to be fine with our Photosite application Kudos

4. YouTube Tutorial
Link to photosite application youtube tutorial with Docker
Link to photosite application youtube tutorial on Ec2

5. Special Issue1 What happens when an instance stops running?
When an instance stops, the data is lost. In order to save the data create image out of your instance. You can use this image to reinstate a instance

Ec2-imagefirst.png

Ec2-Imagecreate.png

Ec2-Imagerunning.png

You cannot store AMI to a s3 bucket but you can store a snapshot of the AMI EBS volume which is automatically stored in a s3 bucket. The other option is you can also export an instance to s3 with create-instance-export-task, for which you will be charged the standard Amazon S3 rates for the bucket where the exported VM is stored. In addition, there might be a small charge for the temporary use of an Amazon EBS snapshot

6. Special Issue 2: What happens when you reboot an instance?
When an instance gets rebooted the IP address changes and the url of our Photosite changes. Users will not be happy about it! To prevent this we will attach static IP to our instance through Elastic IPs

Ec2-elasticIP.png

Ec2-ipCreate.png

Ec2-ipAssociate.png

Ec2-AssociateInstance.png

Ec2-instanceWithIp.png

You cn see our instance has static ip attached to it

Amazon Ec2 vs Elastic beanstalk
EC2 is the Amazon service that lets you create and launch servers in the AWS cloud. It provides a complete web services API to access the various services available on the Amazon Web Services platform.
Elastic Beanstalk orchestrates different AWS services like EC2, Auto Scaling, and S3 for the purpose of deploying elastic cloud applications.