# Bootstrap the Concourse Controller

Before we can initialise the pipeline controller, some secrets need to be added to CredHub.

## Login to CredHub

Ensure the control-tower AWS user's credentials are in ~/.aws/credentials, then

```
$(control-tower info --iaas aws --env --region eu-west-2 netsensia-concourse)
```