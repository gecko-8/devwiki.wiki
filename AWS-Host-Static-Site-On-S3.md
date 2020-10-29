1. Open the AWS Console with a user that has S3 admin access (can create and configure buckets).
1. Navigate to the S3 Console.
1. On the list of buckets, click the Create Bucket button.
1. Enter a bucket name (e.g. mysite.com).
1. Make sure the correct region is selected.
1. Under "Bucket Settings for Block Public Access" de-select "Block all public access".
1. Click Create Bucket button at the bottom.
1. Click on your new bucket.
1. Copy the Amazon Resource Name (ARN) from the top of the page.
1. Click on the Permissions tab.
1. Click Edit next to the Bucket Policy section.
1. Paste the following into the policy to enable public read-only access.
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "PublicReadGetObject",
                "Effect": "Allow",
                "Principal": "*",
                "Action": "s3:GetObject",
                "Resource": "arn:aws:s3:::vipgolf-admin-staging/*"
            }
        ]
    }
    ```
1. Click Save Changes.
1. Click the Properties tab.
1. Scroll to the bottom and click Edit next to Static Website Hosting.
1. Select the Enable radio button.
1. Set Index Document to index.html.
1. Set Error Document to the correct page (usually index.html for SPAs like Vue or React).
1. Click Save Changes.
