### Introduction ###

If you were designing this for a larger scale system, how would you structure & store the transaction data for easy retrieval?


### Components ###

In order to scale the system, there would be an event driven micro services based system having the following components:

* Transactions Service
  - Provides APIs to accept transaction history for a given Wallet Address
  - Submits Transaction History Request to an Event Store

* Event Store: Messaging Bus like Kafka
  - Store all the events and messages in separate topics; Allow services to subscribe to various data topics
  - Allows ordering of messages in a given topic, so easy for publishers to read/write concurrently

* Fetcher Service
  - Get transactions form an external API source and publish data to the event bus
  - Handle Fault Tolerance and Isolate External API Failures

* Writer Service
  - Get Transactions for a given wallet address from the event bus and write it to a file.
  - Publish the file to a CDN so that the client can access it.


### Design and Architecture ###


![image](https://github.com/user-attachments/assets/862b0ed2-0303-4a92-8a66-4a5f6e0849a2)

