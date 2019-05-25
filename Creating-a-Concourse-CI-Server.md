# Creating a Concourse CI/CredHub Server

We created the Netsensia CI server using [Control Tower](https://github.com/EngineerBetter/control-tower)

First, create an IAM user called concourse-creator and ensure that the user has admin access.

```
AWS_ACCESS_KEY_ID=<id> AWS_SECRET_ACCESS_KEY=<secret> \
control-tower deploy --iaas aws --worker-size medium \
--region eu-west-2 --domain concourse.wonderpath.com \
--github-auth-client-id <id> --github-auth-client-secret <secret> \ 
netsensia-concourse
```


