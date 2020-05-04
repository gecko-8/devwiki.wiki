This article assumes you have setup SSH as in: [Setup SSH](https://github.com/gecko-8/devwiki/wiki/AWS-Setup-EB-SSH)

1. SSH to appropriate instance.
1. Get the full image name from the output of:  
```cat /var/app/current/Dockerrun.aws.json```
1. Run the docker container with:  
```sudo docker run -p 80:80 <image name>```