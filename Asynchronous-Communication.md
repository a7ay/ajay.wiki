Applications cannot exist in isolation. Your accounting application has links to documents managed by document service, receives data streams from your e-commerce application, and sends out notifications. The four common patterns of integration between Applications; shared databases, exchanging files, making remote calls, or messaging. 

A shared database pattern is used when integrating applications that are co-located. 

Exchanging data files is common among applications that move large amounts of data periodically. For instance, your application downloads a file of transactions nightly from your banks and add them to your balance sheet. Your application's logs are sent periodically to an application (like splunk) that makes log analysis easier.

Making remote calls is widely adopted pattern. It is easy to start and does not require a toolchain to enable.  a point of point communication can be established by hosting a service and  <<<here>>>

RPC call pattern has a point of point communication, 
multiple services participating in fulfilling a single request
can be scaled by adding multiple instances of the same service


and the majority of applications publish APIs both for internal and external integrations.


 Sharing databases is limited to applications that are hosted together. .   Async messaging is the most reliable way of integration,  integrating application send messages to each other that are processed asynchronously. Messaging technology has evolved both to support both large amounts of data and provide sub-second response time that is expected from direct calls.

A messaging system supports two broad patterns:

Point-to-point messaging: The simplest messaging system has a point-to-point channel in which a publisher writes messages to an endpoint and the subscriber on the other end of the channel will retrieve the message for processing and share the response. To establish a point-to-point channel create a queue with two endpoints, one each for publishing and subscribing messages. Messages are processed in the order they arrive. 

Publish/subscribe: When multiple parties are interested in the same message then publish messages to a topic and every subscriber will receive a copy of the message. For instance, many applications may be interested in the price of a stock or the score of a game.

A messaging system must provide additional capabilities to scale and handle the unique challenges integrations present.

Message filters: point to point channel architecture can cause an operational challenge through the explosion of channels. For instance, anytime a new type of message arrives channel needs to be established with all the subscribers. One way to combat this challenge is to use message filters. All messages are published to the same channel but the subscriber filter the messages they are interested in. New message types would not impact existing subscribers in any way unless you are interested in the message.

Message router: Managing distributed message filter can be challenging, especially when you are making a change and want to ensure it is not causing regression or needs to apply to all the filters, a message router can help centralize this logic. All the filtering logic live in the message router, a router would have a  channel for inbound messages and multiple outbound channels it forwards the message to using the routing logic. A subscriber would connect with the outbound channels.

Canonical data model:  A messaging system to a diverse set of publishers and consumers that manage different schemas can be a challenge to manage. Many one-off point-to-point channels may be required to connect applications that speak the same language. The problem grows as more applications join the messaging system. A  canonical data model adds a level of indirection between applications individual format. Message inside the pipeline flow in a standard model and consuming application will need to understand the canonical model. This is where message transformers can help.

Message transformer: A message transformer (also know as adapters) can be used to transform messages from the canonical data model to an application-specific format. Transformers can help avoid making any changes to the application processing the messages.

Competing consumers: In a point to point channel messages can be processed faster by adding multiple subscribers to the channel.  Messages are delivered to the subscribers in a round-robin. The message order is lost with this strategy.

A message broker is an architectural pattern that can bring message validation, routing, and transformation together to enable integration between applications.  It mediates communication between applications. Message broker can be the central component that receives all messages, transforms them as necessary, and hand them over to a message router for delivering them to the right channel. A single instance of the broker will operate in a hub and spoke model and depending on the complexity of the system it can have a few downsides;  latency will be an issue when publishers and subscribers are geographically distributed, you do not want all message to arrive in a central location and routed back to where the came from. Second, the hub and spoke model is also a single point of failure.  A better approach may be to configure several message brokers, ideally one for each cluster of co-located subscribers.  Subscribers depending on their needs can connect to the closest broker and un-processed messages travel from broker to broker.  Multiple brokers can increase chattiness in the network with messages crisscrossing brokers, but a strategy of prioritizing local brokers over remote brokers can help curb it.

Kafka is a distributed message broker that supports a publish/subscribe style of integration pattern. Kafka provides scale and reliability by operating on a cluster of machines. Producers and consumers are the basic types of users of the system. Producers write messages to topics that are divided into multiple partitions and the partitions are distributed across the cluster. Multiple copies of the same partitions are kept to improve the reliability of the system. This system of partitions also provides a scale where Kafka can be used as a stream processor like Samza and Apache storm.

The cluster can be configured for high consistency or high availability. High consistency can be achieved by making sure each write was successfully replicated across multiple partitions. This may slow down the rate at which new messages can be written. Availability can be increased by managing the number of partitions,  even if one machine goes down consumer will be redirected to other partitions. Apache zookeeper manages information about all the partitions and the role they play in the cluster.


Reference:
Reactive streams: https://blog.redelastic.com/a-journey-into-reactive-streams-5ee2a9cd7e29#.2wqcc3cja
ActiveMQ Topologies : https://activemq.apache.org/how-do-distributed-queues-work.html