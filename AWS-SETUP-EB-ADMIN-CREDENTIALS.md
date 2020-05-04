# Create the User  
1. Log in the AWS console.
1. Open IAM.
1. Click on Users.
1. Click Add User.
1. Set User name to eb-admin.
1. Check Programmatic access.
1. Uncheck AWS Management Console access.
1. Click Next.
1. Select Add user to group.
1. Click Create group.
1. Set Group name to eb-admins.
1. Find the AWSElasticBeanstalkFullAccess policy at the bottom.
1. Select the AWSElasticBeanstalkFullAccess policy.
1. Click Create group.
1. Select the eb-admins group.
1. Click Next.
1. Click Next.
1. Click Create user.
1. Download the .csv file with the credentials.

# Add the Credentials On Your Computer  
1. Find the "credentials" file in your .aws folder (C:\users\<username>\.aws on Windows).
1. Add a section like:
    ```
    [<projectname>-ebadmin-profile]
    aws_access_key_id=<access key id from .csv>
    aws_secret_access_key=<secret access key from .csv>
    region=ca-central-1
    ```
1. Save the file