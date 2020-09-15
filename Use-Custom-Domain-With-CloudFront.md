# Create The Certificate

1. Navigate to the Certificate Manager page.
1. **IMPORTANT** Set your region to US East (N. Virginia).
1. Click Request a Certificate.
1. Select Request a Public Certificate.
1. Click Request a Certificate.
1. Enter the domain name for this certificate.
1. Click Next.
1. Select DNS Validation.
1. Click Next.
1. Click Review.
1. Click Confirm and Request.
1. Add the indicated CNAME record to your domain host.

NOTE: It may take awhile before the certificate is available for use.

# Setup CloudFront

1. Navigate to the CloudFront page in AWS.
1. Click on the Id of the Distribution you want to add the domain to.
1. In the General tab, click Edit.
1. In Alternate Domain Names, add the custom domain name you wish to use.
1. Under SSL Certificate, select Custom SSL Certificate.
    NOTE: If you cannot select this, you may need to wait a bit for the certificate to become available.
1. Under Custom SSL Certificate, in the edit box, select the certificate you created earlier.
1. Click Yes, Edit at the bottom.