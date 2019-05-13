### Introduction to Nomad

The author of the video talks about Nomad which is a HashiCorp tool for automation, scheduling and rescheduling application deployment. The tool uses declarative infrastructure as code for deploying applications. 

Nomad runs on existing infrastructure and manages the applications running on that infrastructure. Nomad can run on Linux, Windows and MacOS and its flexibility allows for running containers, microservices, legacy and batch applications. 

Nomad is a simple and reliable tool that does not need to connect to external storage or coordination with external service, it is a single self contained system. It can scale clusters of tens of thousands of nodes in real world production environment. 

For example if you have multiple clusters deployed in multiple cloud regions. Nomad allows those clusters to be associated together which allows the deployment of jobs in any cluster in any region automatically. 

Nomad can work with other HashiCorp tools  such as Terraform, Consul and Vault which allows for provisioning infrastructure, service discovery and secret management. 

The integration with other HashiCorp tools allows for simplicity, flexibility and scalability of an existing workflow and infrastructure management. 

--------------------------------------------------------------------------------------------------------

### Million Container Challenge (C1M)


C1M challenge is a Nomad showcase that deploys one million Docker containers in Google Cloud to proof that Nomad can handle small and very large deployments. The test was ran on a cluster of five Nomad servers and it completed under five minutes which means that almost 3750 containers were created every second.

When the test was run HashiCorp discovered a raced condition bug in Docker which was caused by starting very large number of containers in very short period of time. 

Other issues like hardware failure, network issues, machine failures and more were discovered but Nomad was able to detect and resolve those issues thanks to its self-healing behavior which is very important in large clusters.

Nomad is a very robust tool that can make hundreds of scheduling decisions at the same time. The C1M showcase proof the commitment and seriousness of HashiCorp when creating tolls such as Nomad. 

-------------------------------------------------------------------------------------------------------------

