## Terminology

These are terms that have a specific meaning when used in the context of the pipeline.

|Term|Description|Example|
|----|-----------|-------|
|`product`|The name of the project within which one or more services are grouped|directorzone,tennisform-widget|
|`component`|A service belonging to the product|api,frontend|
|`environment`|The deployment environment|aat,prod,demo|

These are third-party products and services used by the pipeline.

|Product|Description|Link|
|----|-----------|-------|
|Concourse|A continuous deployment server|https://concourse-ci.org/|
|CredHub|A place to store secrets (passwords, keys, etc...). Secrets are indexed by a directory structure such as concourse/main/my-secret|https://docs.cloudfoundry.org/credhub/|
|Control Tower|Creates a maintains Concourse/CredHub server infrastructure using Terraform|https://github.com/EngineerBetter/control-tower|
|Cloud Foundry|A web hosting platform-as-a-service, to which the pipeline will deploy all services|https://www.cloudfoundry.org/|
|Docker|A container management tool to build and use lightweight linux containers. The Concourse passes resources between containers to perform different tasks at different points in the pipeline. For example, the container used for the deployment part is a lightweight container with the Cloud Foundry CLI installed.|https://www.docker.com/|
|Terraform|A configuration language used to define cloud infrastructure such as virtual servers, database instances, DNS or any other service offered by cloud providers such as AWS and Azure.|https://www.terraform.io/|


