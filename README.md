Distributed Key-Value Storage System
This is a distributed key-value storage system designed to provide both high availability and consistency. Its goal is to ensure that all operations are completed successfully even if a failure occurs, and that a read operation always returns the most recent data.

Key Features
Data Operations: The system supports standard insert, delete, and query operations for any key.

Partitioning: The system consists of five nodes. It does not currently support adding or removing nodes.

Routing: Every node in the system is aware of all other nodes and knows which data partition belongs to which node.

Consistency: It guarantees per-key consistency, ensuring that a read operation for a specific key will always return the most recent value, regardless of which node handles the request.

Concurrent Operations: The system is capable of handling multiple concurrent read and write operations efficiently.

Availability and Failure Management: The system can handle a single node failure during operations. If one node fails, the others continue to function correctly.

Failure Recovery: After a node recovers from a failure, it can automatically copy all the data it missed while it was offline.

Data Replication: Data is replicated across three consecutive partitions. A strategy called Chain Replication is used for this process.