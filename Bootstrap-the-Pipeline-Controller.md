# Bootstrap the Concourse Controller

## Prerequisites

To use the opinionated pipeline initialiser, you will need:

* [A Concourse and CredHub Server](https://github.com/chris-moreton/concourse-pipeline-initialiser/wiki/Creating-a-Concourse-CI-Server)
* The Fly CLI (download from the Concourse Server)
* [The CredHub CLI](https://github.com/cloudfoundry-incubator/credhub-cli)

Before we can initialise the pipeline controller, some secrets need to be added to CredHub.

## Login to CredHub

Ensure the control-tower AWS user's credentials are the default profile in ~/.aws/credentials, then

```
$(control-tower info --iaas aws --env --region eu-west-2 netsensia-concourse)
```

## Set Secrets

Set the following CredHub secrets. They're not all necessarily secret, but this is a simple way to centralise the configuration.

    # The AWS user credentials of the user used by Control Tower
    /concourse/main/pipeline-initialiser/AWS_ACCESS_KEY_ID 
    /concourse/main/pipeline-initialiser/AWS_SECRET_ACCESS_KEY      
    
     # The password for the Concourse "admin" user
    /concourse/main/pipeline-initialiser/CONCOURSE_ADMIN_PASSWORD  
    
    # The deploy key for this repository - store as the "ssh" type
    /concourse/main/pipeline-initialiser/GITHUB_DEPLOY_KEY        
      
    # The GitHub account where this repository is forked
    /concourse/main/pipeline-initialiser/GITHUB_OWNER
    
    # An API token with repository access - this is to avoid getting rate limited by GitHub             
    /concourse/main/pipeline-initialiser/GITHUB_API_TOKEN     
    
    # The name of an S3 bucket to store state - must be readable and writable by the AWS user above             
    /concourse/main/pipeline-initialiser/STATE_BUCKET   

### Initialise the Pipeline Controller

To set this up on a new Concourse instance, you'll need a fork of this project, as you will need to make changes to the config.yml file and push it to GitHub.

The following environment variables should be set

```
CONCOURSE_SERVER=https://concourse.example.com
CONCOURSE_ADMIN_PASSWORD=[YOUR_PASSWORD_HERE]
```

To bootstrap the pipeline initialiser, you need to run:

    cd devops/concourse/
     ./init-me.sh
  
