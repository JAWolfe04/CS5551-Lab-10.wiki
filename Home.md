* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
* Create AWS User
* Install AWS CLI
* Configure AWS CLI
* Create the AWS serverless backend

# Steps
## Create AWS User
The first step is to create an AWS user by logging in to an AWS Account and navigating to IAM. Then press the Add User button, then follow the prompts to finish creating the user. Giving the account "Programmatic access - with an access key" makes using the user much easier. In addition, limiting the permissions is probably a good idea but for this lab since it is temporary the permission is set to "AdministratorAccess". After creating the user, a credentials.csv file can be downloaded to use the user.  
![Create AWS User]()

## Install AWS CLI
Next the AWS CLI version 2 for Windows was installed from the [MSI installer](https://awscli.amazonaws.com/AWSCLIV2.msi).  
![Install AWS CLI]()

## Configure AWS CLI
Enter the command prompt, enter "aws configure" and fill in the prompts with the info in the credentials.csv to complete the configuration.  
![Configure AWS CLI]()

## Create the AWS serverless backend
### Create the Execution Role
Create an AWS role to execute lambda functions by navigating to the [roles page](https://console.aws.amazon.com/iam/home#/roles), clicking on Create role and entering the prompts to create a role like the following:  
![Execution Role Review]()

### Create Buckets and Upload a Sample Object
Create S3 buckets by navigating to the [S3 console](https://console.aws.amazon.com/s3), creating one bucket called cs5551lab10 and another named cs5551lab10-resized then uploading a HappyFace.jpg to cs5551lab10 as a sample object.  
![Created bucket with object]()

### Create the Function

### Test the Lambda Function

### Configure Amazon S3 to Publish Events

### Test the Setup

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/##########/0.jpg)](https://www.youtube.com/watch?v=###########)

# References
1. [Creating an IAM User in Your AWS Account](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html)
2. [Installing the AWS CLI version 2](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
3. [Configuring the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)
4. [Tutorial: Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html)