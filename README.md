# Answer to Modul Questions

**a. How much data your publisher program will send to the message broker in one run?**

In a single execution of the publisher program, it sends exactly 5 events to the message broker. Each of these events is an instance of the `UserCreatedEventMessage` struct, which contains two string fields: `user_id` and `user_name`. The source code explicitly triggers five separate `publish_event` calls for five different users—Amir, Budi, Cica, Dira, and Emir—each assigned a unique ID from "1" to "5". These events are sent to the "user_created" event channel within the broker. This process demonstrates the "fire and forget" nature of the broker topology, where the publisher sends its data and immediately moves on to the next task without waiting for a response from the consumer.

**b. The URL of "amqp://guest:guest@localhost:5672" is the same as in the subscriber program, what does it mean?**

The use of the identical URL in both programs indicates that both the publisher and the subscriber are connecting to the same instance of the RabbitMQ message broker. In an event-driven architecture, the programs are independent and do not communicate directly; instead, they rely on this shared broker to pass messages between them. By using the same connection string, both programs target the same network address (localhost), the same port (5672), and use the same authentication credentials (guest username and password). This shared access point allows the publisher to broadcast an event into a specific channel and ensures the subscriber is listening to that exact same "post office" to retrieve it. Without pointing to the same URL, the subscriber would be unable to find and process the events being broadcast by the publisher, effectively breaking the communication chain.

# Observing Message Rate Spikes in RabbitMQ**

![RabbitMQ Spikes](sceen-captures/spike-rabbitmq.jpeg)

When I execute the `cargo run` command in the publisher directory, the program connects to the RabbitMQ broker via the AMQP protocol and broadcasts a series of events. These events are immediately visible on the RabbitMQ Management Dashboard, specifically as spikes in the "Message rates" chart. Each spike corresponds to the burst of 5 `UserCreatedEventMessage` events being sent into the `user_created` event channel.

These visual spikes represent the throughput of the system, showing the exact moment the broker receives data from the publisher and then delivers it to the connected subscriber(s). Because the publisher is designed with a "fire and forget" logic, it sends all five events almost instantaneously, causing the sharp vertical rise seen in the chart. As the subscriber processes these messages or as the broker finishes its delivery cycle, the rate drops back down to zero, completing the "spike" shape. Monitoring these rates is a critical feature of the Advanced Message Queuing Protocol (AMQP), as it allows architects to observe system load and apply programmatic load balancing if the message volume becomes too high for a single consumer to handle.
