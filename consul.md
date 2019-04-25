### Intro to consul 

HashiCorp Consul is a tool that provides solution to connect and discover applications across dynamic infrastructure. 

It discovers, configures and segment services that allows micro service architecture to work and provide health checks, load balancing, service graph, identity enforcement and key-value store. 

Service discovery is one of the key features of Consul. It makes is simple for services to connect and register with other services via DNS or HTTP.

Health check provides alerts about any issues in a cluster for example and prevents for traffic to be routed to unhealthy hosts.

Key-value storage allows for storing dynamic configurations, flagging and coordination.

Service segmentation enables secure service to service  communication with automatic encryption and identity authorization.

Consul can also be used in data center environments located in different regions.

--------------------------------------------------------------------------------------------------------------

### SWIM protocol 

Scalable Weakly-consistent Infection-style Process Group Membership Protocol is a protocol that allows nodes in distributed network to collaborate and send messages to each other. 

Scalable - means that the protocol is designed for large networks that have thousands of nodes that can handle large amount of messages that are sent between them.

Weakly Consistent - means that every node will have different view of its surrounding environment which expected to change over time as nodes exchange information.

Infection Style - means that each node is expected to exchange information with a subset of its peers, so information flows in the network similar to the spread of an epidemic in the general population.

Membership Protocol means that SWIM protocol should answer the question - who are my live peers. 

--------------------------------------------------------------------------------------------------------------

