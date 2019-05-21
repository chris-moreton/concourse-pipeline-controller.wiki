# Netsensia Deployment Pipeline

The deployment pipeline is a set of tools and processes to get code from development into a production environment using continuous integration and deployment.

A thumbnail shot of project pipeline is shown below. 

![Directorzone Pipeline](https://i.ibb.co/2M1sgH3/Screenshot-from-2019-05-21-17-40-22.png)

The coloured boxes are jobs, the black boxes are resources. Jobs take resources as inputs and create resources as outputs. 

Updated resources can, but don't have to, trigger other jobs. The visualisation shows the input and output resources of each job and which jobs, if any, a given resource triggers.

