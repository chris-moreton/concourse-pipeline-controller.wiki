

We created the Netsensia CI isntance using [Control Tower](https://github.com/EngineerBetter/control-tower)

First, create an IAM user called concourse-creator and ensure that the user has admin access.

Follow the  [Control Tower](https://github.com/EngineerBetter/control-tower) instructions - in summary, it is as simple as running one command:

```
AWS_ACCESS_KEY_ID=<id> AWS_SECRET_ACCESS_KEY=<secret> \
control-tower deploy --iaas aws --worker-size medium \
--region eu-west-2 --domain concourse.wonderpath.com \
--github-auth-client-id <id> --github-auth-client-secret <secret> \ 
netsensia-concourse
```

Once you have your Concourse instance running, you will need:

* The Fly CLI (download from the Concourse Server)
* [The CredHub CLI](https://github.com/cloudfoundry-incubator/credhub-cli)

The following environment variables should be set

```
CONCOURSE_SERVER=https://concourse.example.com
CONCOURSE_ADMIN_PASSWORD=[YOUR_PASSWORD_HERE]
CONCOURSE_NAME=netsensia-concourse
```

The CONCOURSE_NAME is the name of the Concourse instance that you set when creating the Concourse server with [Control Tower](https://github.com/EngineerBetter/control-tower).

Before we can initialise the pipeline controller, some secrets need to be added to CredHub.

## Login to CredHub

Ensure the control-tower AWS user's credentials are the default profile in ~/.aws/credentials, then

```
eval $(control-tower info --iaas aws --env --region eu-west-2 $CONCOURSE_NAME)
```

## Set Secrets

Set the following CredHub secrets. They're not all necessarily secret, but this is a simple way to centralise the configuration.

#### Set the AWS user credentials of the user used by Control Tower

    credhub set -n /concourse/main/pipeline-controller/AWS_ACCESS_KEY_ID --type value --value <secret>
    credhub set -n /concourse/main/pipeline-controller/AWS_SECRET_ACCESS_KEY --type value --value <secret>

#### Set the password for the Concourse "admin" user
    credhub set -n /concourse/main/pipeline-controller/CONCOURSE_ADMIN_PASSWORD --type value --value <secret>

#### Set the owner of the GitHub account where this repository is forked

    credhub set -n /concourse/main/pipeline-controller/GITHUB_OWNER --type value --value <e.g. chris-moreton>

#### Set an API token with repository access

This is to avoid getting rate limited by GitHub, which happens very quickly when running pipelines that use git resources.
             
    credhub set -n /concourse/main/pipeline-controller/GITHUB_API_TOKEN --type value --value <secret>

#### Set the name of an S3 bucket to store state

This must be readable and writable by the AWS user above

    credhub set -n /concourse/main/pipeline-controller/STATE_BUCKET --type value --value <e.g. netsensia-concourse-state>

#### Store CredHub Client and Secret

We store these so that applications can use CredHub to access secrets while building their own infrastructure

You can find these values using

    control-tower info --iaas aws --env --region eu-west-2 $CONCOURSE_NAME

Then, store them

    credhub set -n /concourse/main/pipeline-controller/CREDHUB_CLIENT --type value --value ...
    credhub set -n /concourse/main/pipeline-controller/CREDHUB_SECRET --type value --value ...
    credhub set -n /concourse/main/pipeline-controller/CONCOURSE_HOST --type value --value concourse.example.com   

Set the Cloud Foundry credentials

    credhub set -n /concourse/main/pipeline-controller/CLOUD_FOUNDRY_ORGANISATION_NAME --type value ---value <example>
    credhub set -n /concourse/main/pipeline-controller/CLOUD_FOUNDRY_ORGANISATION_GUID --type value ---value <example-guid>
    credhub set -n /concourse/main/pipeline-controller/CLOUD_FOUNDRY_DEPLOY_USER --type user --username EXAMPLE_USER --password EXAMPLE_PASSWORD

## Initialise the Pipeline Controller

To set this up on a new Concourse instance, you'll need a fork of this project, as you will need to make changes to the config.yml file and push it to GitHub.

To bootstrap the pipeline initialiser, you need to run:

    cd devops/concourse/
    ./init-me.sh

