Welcome to the web sys wiki!

Section 1: Intro and Purpose

This project describes the MVC (model-view-controller) based photo-sharing website using Ruby-on-Rails with SQLite database and deploying into an Amazon EC2 instance. The objective of this project is to get hands-on experience in creating a photo-site application in Ruby on Rails, creating and using a Docker Container, deploying Ruby on Rails system into Docker Container and Docker Container to an EC2 (AWS) instance.

• Creating Photo-site Application 
• Using S3 to store the photos used in this project. 


• Creating Photo-site Application :

We start by creating three models- User, Photo, Comment. Migration files are updated to create tables in the database and the Controller is created to get the data from the database. Create controllers and views that implement two URLs.

The following URLs are created:

localhost:3000/user/index - displays a list of all users in the database.

localhost:3000/user/photo/id – return a web page displaying all of the photos belonging to that user.

How to set up an S3 bucket
S3 bucket has been used in this project to store all the photo files used in this project. Below is the stepwise procedure on how to set up the S3 bucket.

Step 1: Open the AWS Console 

Step 2: Select S3 under the Storage category 

Step 3: Click on the Create bucket button 

Step 4: Enter a bucket name 

Step 5: Click on create 

Step 6: Click on the bucket created then click on the upload button to upload the files 

Step 7: Add the files that need to be uploaded

Step 8: Once all the files are uploaded, click on a file, and then go to the Permissions section and click on the radio button in the Public access section. 

 Step 9: Then click on the checkbox next to Read Object and click on save. 

Step 10: Now click on the bucket on the top left corner and click on the Permissions tab and click on edit. 

Step 11: Uncheck the checkbox next to Block all public access and click on save. 21

Step 12: Now, type confirm, and press the confirm button. 

Step 13: Public access has been granted now. 

Step 14: Now click on the file and go to Overview and click on the Object URL. The image should be displayed.

https://github.com/GunaTeja98/websys/wiki/Home:

URL to YouTube Video (that features going over how you created your EC2 configured instance): https://www.youtube.com/watch?v=rNjKQxRHeIM&feature=youtu.be

URL showing the launch of EC2 instance: 





SECTION 3 :
The docker part of the project is not functioning

SECTION 4: YouTube URL
This  Youtube video covers all the below points :

Youtube video covers all the below points

shows setup of EC2 instance with Ruby on Rails YouTube URL: 

shows setup of an EC2 instance with PhotoSite files on S3 URL showing Setup of an EC2 instance with PhotoSite files on S3: 

shows AWS console where deploy EC2 instance URL to AWS console where deploy EC2 instance: 

Browser bringing up PhotoSite 2 URLs now deployed on AWS and working: 

SECTION 5 and 6: Special ISSUE 1 and Special ISSUE 2
URL showing solution: 
THANK YOU