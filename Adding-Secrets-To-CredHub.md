# Adding Secrets To CredHub

## Prerequisites

You have installed the [Concourse Server](https://github.com/chris-moreton/concourse-pipeline-initialiser/wiki/Creating-a-Concourse-CI-Server)

## Authenticating against CredHub

To get the environment variables required to authenticate against CredHub, run

```
control-tower info --iaas aws --env --region eu-west-2 netsensia-concourse
```

You can load these values into your environment using

```
eval $(control-tower info --iaas aws --env --region eu-west-2 netsensia-concourse)
```

## Adding secrets

The following is an example of adding a 'value' type secret to CredHub. There are other types of secret that can be added, which are detailed in the [CredHub Documentation](https://docs.cloudfoundry.org/credhub/)

```
credhub set -n /concourse/main/cat-name --type value --value milo
```



