# EBS

## “Cannot stop running container” error when deploying  
1. Open the EBS environment in the AWS console.
1. Click the Actions button in the top right
1. Select Restart App Servers
1. Wait until the restart is complete and then try deploying again

## 400 error on endpoints with data payloads
1. Turn off the Nginx proxy
    1. Open AWS EBS Environment
    1. Click Configuration
    1. Open the Software section
    1. Set Proxy Server to None
    1. Save your changes
