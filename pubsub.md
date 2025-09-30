## PubSub  
- Message queue service
   - One application/service writes messages
   - Another application/service reads messages
   - Asynchronous
- Topic stores messages
- Subscription enables application to read messages in queue


![image](https://github.com/user-attachments/assets/5232e1dd-008c-4e9e-84a0-7b24dbc4df7b)  

The following are the components of a Pub/Sub service:

- **Publisher** (also called a producer): creates messages and sends (publishes) them to the messaging service on a specified topic.
- **Message**: the data that moves through the service.
- **Topic**: a named entity that represents a feed of messages.
- **Schema**: a named entity that governs the data format of a Pub/Sub message.
- **Subscription**: a named entity that represents an interest in receiving messages on a particular topic.
- **Subscriber** (also called a consumer): receives messages on a specified subscription.




![image](https://github.com/user-attachments/assets/4caf1ac4-218d-46d9-a7c3-d8269ed88c4f)
The following steps describe how a message flows in Pub/Sub:  

1. A publisher application sends a message to a Pub/Sub topic.
2. The message is written to storage.  
3. Along with writing the message to storage, Pub/Sub delivers the message to all the attached subscriptions of the topic. In this example, it's a single subscription.
4. The subscription sends the message to an attached subscriber application.
5. The subscriber sends an acknowledgment to Pub/Sub that they have processed the message.

After at least one subscriber for each subscription has acknowledged the message, Pub/Sub deletes the message from storage.


### Pub/Sub publish and subscribe pattern  
![image](https://github.com/user-attachments/assets/a32aa649-d51c-4e10-9fb3-c0c047100581)

### Pull vs Push subscription  
| Feature          | Pull Subscription                 | Push Subscription                      |
|------------------|-----------------------------------|----------------------------------------|
| Delivery Method  | Client pulls messages             | Server pushes messages                 |
| Control          | More control over processing      | Less control, automatic delivery       |
| Latency          | Higher (depends on polling)       | Lower (real-time)                      |
| Setup            | Simple (no public endpoint)       | Needs public HTTP(S) endpoint          |
| Best For         | Batch jobs, throttled processing  | Real-time apps, webhooks               |
