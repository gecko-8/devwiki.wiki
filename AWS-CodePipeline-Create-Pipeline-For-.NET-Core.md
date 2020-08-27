[Up](https://github.com/gecko-8/devwiki/wiki/AWS-CodePipeline)  

# Introduction

In this guide, we'll use AWS CodePipeline to orchestrate a deployment from AWS CodeCommit to AWS Elastic Beanstalk. We'll cover two cases:  
1. A single Docker based .NET Core project
1. a multi-container Docker based .NET Core project with an Admin panel, API, and Nginx container to route requests

We'll use the following AWS services:  
1. CodePipeline - Manages the whole process
1. CodeCommit - Stores the code repository
1. CodeBuild - Builds the Docker image(s)
1. CodeDeploy - Triggers the Elastic Beanstalk deployment once Docker image(s) are created
1. Elastic Beanstalk (EBS) - Hosts the resulting site using EC2 instances
1. S3 - Stores the code between CodeCommit and CodeBuild
1. Elastic Container Registry (ECR) - Stores the Docker image(s)

**IMPORTANT:** Create all resources in the same AWS region (e.g. ca-central-1)

# Prerequisites

* Docker-based .NET Core project
* AWS CodeCommit repository with your code project

# Create the ECR

1. Log into the AWS console with the root user or an admin user with ability to manage ECR services.
1. Navigate to the ECR page.
1. Select Repositories on the left-hand nav.
1. Click the Create Repository button at the top right.
1. Enter a name in the Repository Name field. This could just be the name of your project.
1. Click the Create Repository button.
1. Record the full repository URI from the Repositories list that appears, you'll need it shortly.

# Create the EBS Environment

1. Create the environment. We won't go into the details of this here as it's very project specific. The important item to remember is to choose the correct Docker environment type (single or multi-container).

# Add Project Files

We need to add a few files to our project that AWS will use to perform the build and deployment operations.

## buildspec Files

### Single Container Project

1. Add a buildspec.yml file at the root of your project. It should look a lot like the following:

```
version: 0.2

phases:
  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - $(aws ecr get-login --no-include-email --region $AWS_DEFAULT_REGION)
  build:
    commands:
      - echo Build started on `date`
      - echo Building the Docker image...          
      - docker build -t $IMAGE_REPO_NAME:$IMAGE_TAG -f ./Dockerfile .
      - docker tag $IMAGE_REPO_NAME:$IMAGE_TAG $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME:$IMAGE_TAG      
  post_build:
    commands:
      - echo Build completed on `date`
      - echo Pushing the Docker image...
      - docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME:$IMAGE_TAG
artifacts:
  files: Dockerrun.aws.json
```

* The "pre_build" phase just connects to ECR. 
* The "build" phase actually builds and tags your docker images. You may need to change the path of your Dockerfile to match your project structure.
* The "post_build" phase pushes the Docker image to ECR.
* The "artifacts" section is very important as EBS will need the Dockerrun.aws.json file to actually deploy your Docker images. We'll create this file next.

### Multi Container Project

1. Perform the above Single Container Project steps for each of your containers. Name the files `buildspec.<project identifier>.yml`, where <project identifier> can be anything (e.g. admin, api, or nginx). The location of your Dockerfiles will also need to be adjusted to point to the correct files.

## Dockerrun.aws.json File

### Single Container Project

Add a Dockerrun.aws.json file to the root of your project. Here's an example:

```
{
  "AWSEBDockerrunVersion": "2",
  "Image": {
    "Name": "<ECR URI recorded earlier>:latest",
    "Update": "true"
  },
  "Ports": [
    {
      "ContainerPort": "80",
      "HostPort": "80"
    }
  ]
}
```

### Multi Container Project

Add a Dockerrun.aws.json file to the root of your project. Here's an example that has 3 containers (admin, api, nginx):

```
{
  "AWSEBDockerrunVersion": "2",
  "containerDefinitions": [
    {
      "name": "webapi",
      "image": "<ECR URI recorded earlier>:api",
      "hostname": "webapi",
      "essential": true,
      "memory": 876
    },
    {
      "name": "admin",
      "image": "<ECR URI recorded earlier>:admin",
      "hostname": "admin",
      "essential": true,
      "memory": 674
    },
    {
      "name": "nginx",
      "image": "<ECR URI recorded earlier>:nginx",
      "hostname": "nginx",
      "essential": true,
      "portMappings": [
        {
          "hostPort": 80,
          "containerPort": 80
        }
      ],
      "links": [ "admin", "webapi" ],
      "memory": 250
    }
  ]
}
```

An important note is the "links" section in the nginx entry. This tells EBS that the nginx container can access the admin and webapi containers which is necessary for routing.

