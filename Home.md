Welcome to the CS651 wiki!

# *Section 1*

Welcome to the Photosite wiki! 
Photosite link: http://54.91.113.251:3000/user/index

youtube links for the project:

photosite-1: https://youtu.be/jhkGOh5oOU4
photosite-2: https://youtu.be/7TPlmhKkB8s
photosite-3: https://youtu.be/9OmUsGxwOYY

*# Description * Application Name: Photosite in Ruby on Rails using SQLlite Database 

Description: In this project the first URL: user/index will display a webpage that lists the information of all the users (userid, first name, last name). Clicking on the user's first name, which is a link will navigate to the second URL:/photo/index/id. This page will display the user photo, photo creation time, comments on that photo and comment created time, name of the user who commented.

# *Section 2*

Demonstration of Project:```` This is the first page showing the list of users with their id’s and names. Here the ‘first-name’ should be a link to the user’s respective page containing their photos and comments. I have the user id as the link.


![user_index](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/IPv4address.png)

Given below is the example of the pages of each user, displaying their photo, comments, and date.


![photo_user_link](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/IPv4pic.png)


The photos are uploaded in Amazon AWS S3 bucket with bucket name: vsiripurapu as shown in the below screenshot

![S3 bucket](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/S3-1.png)

Here one can see in the "inspect" page that the source of images is AWS S3 bucket vsiripurapu

 ![bucket link in image](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/S3-2.png)
 ![bucket link in image](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/S3-3.png)

Here one can see in the permissions made public for the images in AWS S3 bucket vsiripurapu

 ![bucket link in image](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/S3-4.png)

Here one can see the uploaded photos confirmation in AWS S3 bucket vsiripurapu

 ![bucket link in image](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/S3-5.png)
 

# *Section 3*

Docker container
We create a Docker image with Dockerfile and push it to our Docker Hub

*Step 1*

Create Dockerfile

![dockerfile](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Dockerfile.png)

*Step 2*

create a docker image with the following command

docker image build -t gunateja/photositer-web .

![img build](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Dockerimgbuild.png)

*Step 3*

Provision a docker container with the image created via the following command

 docker run -p 3000:3000 gunateja/photositer-web

We can see a list of images created as below:

![7](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Dockerrun2.png)

*Step 4*

Login to docker and push our Docker image to Docker Hub

docker login

![7](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Dockerlogin.png) 

docker push gunateja/photositer-web


![8](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Dockerpush.png)

Now we can see our docker hub has repository created


![docker hub](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/DockerRepo.png)
![docker desktop running](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/DockerDeskRun.png)



*Step 5*

*EC2*

Launch EC2 instance with the following screenshots of settings

![ec2 instance ami](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/EC2-1.png)

![ec2 instance type](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/EC2-2.png)

![ec2 review](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/EC2-2.png)


Now we can see our EC2 instance running 

![instance run](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/EC2-3.png)

Next is connecting to our instance

*Step 6*

We will use SSH client Putty for connecting to our instance

Add public IPv4 address of our instance in the host/IP address field of Putty

![putty1](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/putty1.png)

Type in the username in the "Data" tab of Putty, in my case it is:

"ec2-user"

![putty2](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/puttyconnect.png)

Browse and put in the private key for our instance (.ppk version converted from .pem version, through puttygen)

![putty3](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/ppkfile.png)

Next click open, and our instance should be connected

![9](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/privkey.png)
![99](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Puttylogin.png)



*Step 7*

Install Docker on our EC2 instance with the following commands

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io

![10](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/ubuntu-1.png)
![10](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/ubuntu-2.png)


*Step 8*

Pull docker image from docker hub

docker pull gunateja/photositer-web

![10](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Dockerpush.png)


*Step 9*

Add User to docker group to run docker commands without sudo


sudo usermod -aG docker ${USER}

![10](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/ubuntu-2.png)


Step 10

run docker container

docker run -p 3000:3000 gunateja/photositer-web

![docker running on ec2](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/Dockerrun2.png)

And now in browser use EC2 instance's public IPv4 address combined with the port in use to see our photosite-web app running on our EC2 instance

http://54.163.202.118:3000/user/index

We can see our user page here

![photosite web app running on EC2](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/IPv4address.png)

This is one of the photos pages

![photos page on ec2](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/IPv4pic.png)

# *Section 4*

Discussion of the part not implemented

Everything running successfully

Project Status: Successfully completed project. 

Included all aspects - Docker push, Amazon Instance, Image pull, and Application run.


# *Section 5*

Special Issue 1 When an instance stops running we can freeze it by using AMIs (Amazon Machine Image). This will store the state of the application and there won't be any data loss. For Complete implementation, we need to create an Amazon S3 bucket and export this EC2 image to it.

# *Section 6*

Special Issue 2 The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs and allocate them to one instance. This way we can have the same IP even if the Instance stops or reboots.

![photos elastic](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/ElasticIP1.png)
![photos elastic](https://github.com/GunaTeja98/websys/blob/master/app/assets/images/ElasticIP2.png)

[![elastic]](https://youtu.be/8Q0RBKy8aFg)

# *Section 7*

In Amazon EC2 the user has to do most of the installation (of ruby, gems, etc.) and push/pull of images. In ElasticBeanstalk this is done automatically. Another difference is that EBS is completely free of cost, unlike EC2.

Amazon Ec2 vs Elastic beanstalk
EC2 is the Amazon service that lets you create and launch servers in the AWS cloud. It provides complete web services API to access the various services available on the Amazon Web Services platform.
Elastic Beanstalk orchestrates different AWS services like EC2, Auto Scaling, and S3 for the purpose of deploying elastic cloud applications.