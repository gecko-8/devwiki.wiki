[Back](https://github.com/gecko-8/devwiki/wiki/AWS-CodeCommit)

# Create the Group

1. Log into the AWS console with either the root account or an account with full IAM access.
1. Navigate to the IAM page.
1. Click on Groups in the left nav.
1. Click the Create New Group button.
1. Enter the group name (e.g. Developers or CodeAccess).
1. Click Next Step.
1. In the Search box, enter CodeCommit.
1. Add a check next to AWSCodeCommitFullAccess or AWSCodeCommitPowerUser.  
    **NOTE:** AWSCodeCommitFullAccess allows user to do everything to do with CodeCommit including adding and deleting repositories. AWSCodeCommitPowerUser allows them to do everthing except adding and deleting repositories.
1. Click Next Step.
1. Click Create Group.

# Add a User to the Group

1. In the IAM Groups list, click on the group you wish to add a user to.
1. On the Users tab, click the Add Users to Group button.
1. Find the user in the list.
1. Add a check in the box next to the user name.  
   **NOTE:** You can add multiple users here as well.
1. Click Add Users.