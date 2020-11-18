NOTE: These instructions will give a user full access to all CodeCommit repositories in the account. You can also create more granular policies to control what repositories they can access, what operations they can perform, etc.

1. Login into your AWS Console with either root access or a user with full access to manage users and policies.
1. Navigate to the IAM page.
1. Find the user you would like give access to CodeCommit.
1. Click on the user.
1. Select the Permissions tab.
1. Click the Add Permissions button.
1. Click on Attach Existing Policies Directly.
1. In the Search box, enter CodeCommit.
1. Add a check next to AWSCodeCommitFullAccess or AWSCodeCommitPowerUser.
    NOTE: AWSCodeCommitFullAccess allows user to do everything to do with CodeCommit including adding and deleting repositories. AWSCodeCommitPowerUser allows them to do everthing except adding and deleting repositories.
1. Click Next: Review.
1. Click Add Permissions.
1. Select the Security Credentials tab.
1. Under HTTPS Git Credentials for AWS CodeCommit, click the Generate Credentials button.
1. Record the generated credentials as these are what will be used to access CodeCommit through GIT (not the user login).