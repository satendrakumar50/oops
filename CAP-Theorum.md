CAP Theorem in Distributed Systems
1. What is a Distributed System?
A distributed system is a collection of multiple independent computers (nodes or servers) that communicate over a network and work together to provide a service.

For example, an Uber-like application may have separate services or servers for:
- User information
- Driver information
- Ride bookings
- Payments
Distributed systems are used for scalability, performance, high availability, and fault tolerance. However, because multiple nodes communicate over a network, network failures can occur.
2. What is CAP Theorem?
CAP stands for:
- C – Consistency
- A – Availability
- P – Partition Tolerance
The CAP theorem states that when a network partition occurs in a distributed system, the system cannot guarantee both strong consistency and availability at the same time.

In other words, during a network partition, a distributed system must choose whether to prioritize consistency or availability while tolerating the partition.
Important: CAP is about network partitions, not every kind of error or failure.

3. Understanding the Three Properties
C – Consistency
Consistency means every successful read returns the most recent successfully written value (or an error).

In simple words, users should not receive stale data when the system promises strong consistency.

Example:

Initially, two database replicas contain the same balance:
Server A: ₹10,000
Server B: ₹10,000
A withdrawal of ₹2,000 is successfully written to Server A:
Server A: ₹8,000
Server B: ₹10,000
If a read from Server B returns ₹10,000 after the write has completed, it is stale. A strongly consistent system must prevent that stale read, perhaps by waiting, routing the read to an authoritative node, or returning an error.

After replication catches up:
Server A: ₹8,000
Server B: ₹8,000
Both replicas now have the latest value.

Interview note: CAP consistency is not the same as ACID consistency. CAP consistency concerns whether reads reflect the latest successful writes across distributed nodes.
A – Availability
Availability means every request received by a non-failing node gets a response, even if that response may contain stale data.

Example:
Server A: ₹8,000
Server B: ₹10,000
If Server B responds with ₹10,000 despite being out of date, it is prioritizing availability over strong consistency.

A system that prioritizes consistency may instead reject or delay the request if it cannot confirm the latest value.

Interview note: CAP availability is not simply the same as uptime or a percentage such as 99.99%. It is a guarantee about responses during a network partition.
P – Partition Tolerance
Partition tolerance means the system can continue operating despite network communication failures between nodes.

Example:

Initially:
Server A <------> Server B <------> Server C
A network failure separates the nodes:
Group 1                 Group 2

Server A                Server B
                        Server C

   Communication between the groups is broken
The servers may still be running, but they cannot communicate across the partition.

A partition-tolerant system is designed to handle this situation rather than assuming the network will always work.
4. Why Can't We Guarantee All Three?
Imagine two replicas:
Initially:
Server A = ₹10,000
Server B = ₹10,000
A network partition occurs, so the servers cannot communicate. A withdrawal updates Server A:
Server A = ₹8,000
Server B = ₹10,000
A user now sends a read request to Server B.

The system has two broad choices.
Choice 1: CP – Consistency + Partition Tolerance
The system cannot verify whether ₹10,000 is still the latest value. To preserve strong consistency, it refuses or delays the read rather than returning potentially stale data.
- Consistency: Prioritized
- Availability: Some requests may be rejected or delayed
- Partition tolerance: The system handles the partition
User
  |
  v
Server B
  |
  v
Cannot verify latest data
  |
  v
Request delayed or rejected
This is a CP choice during the partition.
Choice 2: AP – Availability + Partition Tolerance
The system responds using its locally available data:
Response: Account balance = ₹10,000
The response is available, but it may be stale.
- Consistency: Strong consistency is not guaranteed during the partition
- Availability: Prioritized
- Partition tolerance: The system handles the partition
After communication is restored, replicas may synchronize.

This is an AP choice during the partition.
5. CAP Combinations
CP – Consistency and Partition Tolerance
- Preserves strong consistency during a partition.
- May reject or delay some requests.
- Useful when returning stale data would be unacceptable.
AP – Availability and Partition Tolerance
- Continues responding during a partition.
- Some responses may contain stale data.
- Replicas may converge after communication is restored.
CA – Consistency and Availability
- Can provide consistency and availability while nodes can communicate.
- Cannot guarantee both when a network partition occurs.
- A single-node database is sometimes described as CA-like while the node is operational, because it does not have a multi-node partition to tolerate.
Important interview clarification: People often say CAP means “choose any two.” More precisely, in a distributed system that must tolerate network partitions, when a partition actually occurs, the trade-off is between consistency and availability. Partition tolerance is not realistically optional if the system must continue despite network failures.
6. Eventual Consistency
Eventual consistency means that if no new updates occur and communication between replicas is restored, the replicas will eventually converge to the same value.

Example:
Before update:
Server A = ₹10,000
Server B = ₹10,000

After a write reaches Server A:
Server A = ₹8,000
Server B = ₹10,000

After replication catches up:
Server A = ₹8,000
Server B = ₹8,000
The replicas temporarily had different values, but eventually became consistent.

Eventual consistency can be suitable for data such as:
- Social media likes and comments
- View counts
- Some product reviews
- Recommendation data
- Some distributed cache data
It may be unsuitable for operations where stale information can cause serious correctness problems, such as assigning the same driver to two rides.
7. Real-World Database Examples
These are simplified, general descriptions. Actual guarantees depend on configuration, read/write settings, replication, and the operation being performed.
Database	General CAP-related description
Apache Cassandra	AP-oriented design
Amazon DynamoDB	Guarantees depend on consistency options and operation
MongoDB	Can make CP-oriented choices with suitable replica-set settings
HBase	Generally CP-oriented
Single-node MySQL	CA-like while the node is operational; it does not provide multi-node partition tolerance
Avoid claiming that a database is always purely CP or AP without explaining its configuration and operation.
8. CAP Theorem vs ACID Properties
CAP Theorem	ACID Properties
Concerns distributed-system trade-offs	Concerns database transaction properties
Consistency, Availability, Partition Tolerance	Atomicity, Consistency, Isolation, Durability
Focuses on behavior during network partitions	Focuses on reliable and correct transactions
ACID means:
- Atomicity: Either all operations in a transaction happen or none happen.
- Consistency: A transaction preserves database rules and constraints.
- Isolation: Concurrent transactions do not interfere incorrectly.
- Durability: Committed data survives failures.
CAP consistency and ACID consistency are different concepts.
9. Practical Example: Uber-Like Booking System
Imagine an application with user, driver, and booking services.
Driver assignment
A driver should not be assigned to two rides at the same time.

For example:
Request 1 → Driver A assigned to Booking 101
Request 2 → Driver A assigned to Booking 102
The backend should use a consistency-preserving mechanism such as an atomic conditional update, transaction, or suitable coordination mechanism to prevent duplicate assignment.
Driver location
Driver location changes frequently. A small delay in showing the latest location may be acceptable in some parts of the application.

For example:
Server A → Location 12.9716, 77.5946
Server B → Location 12.9715, 77.5945
A system may accept temporary differences and synchronize later.

Key lesson: Different features in the same application can have different consistency and availability requirements. CAP is not necessarily one global setting for the entire application.
10. Interview-Ready Explanation
You can explain CAP theorem like this:
CAP theorem is a concept in distributed systems. It states that when a network partition occurs between multiple nodes or servers, we cannot guarantee consistency and availability at the same time while tolerating that partition.

CAP stands for:
1. Consistency: Every read returns the latest successfully written data, or an error.
2. Availability: Every request to a non-failing node receives a response, even if the data might be outdated.
3. Partition Tolerance: The system continues operating despite network communication failures between nodes.
During a network partition, we have to choose between prioritizing consistency and prioritizing availability.

If the interviewer asks: “What is a network partition?”
You can answer:
A network partition occurs when multiple servers in a distributed system cannot communicate with each other because of a network failure, even though the servers themselves might still be running.

CP and AP in one sentence
- CP: Prioritize consistent data, even if some requests are rejected or delayed.
- AP: Prioritize responding to requests, even if some responses contain outdated data.
11. Common Interview Mistakes
1. Do not say CAP applies whenever “any error” occurs. It specifically concerns network partitions.
2. Do not say availability means the application never goes down. CAP availability has a precise meaning during partitions.
3. Do not say partition tolerance means preventing network failures. It means handling them.
4. Do not confuse CAP consistency with ACID consistency.
5. Do not say every database is permanently and exclusively CP or AP. Configuration and operation matter.
6. Do not say eventual consistency means replicas update at exactly the same time. They may temporarily differ.
12. Quick Revision
Term	Remember it as
Consistency	Read the latest successful write
Availability	Every request to a non-failing node gets a response
Partition Tolerance	Handle communication failures between nodes
CP	Prefer consistency during a partition
AP	Prefer availability during a partition
Eventual Consistency	Replicas converge after updates stop and communication is restored
One-Line Interview Answer
“CAP theorem states that in a distributed system, when a network partition occurs, we cannot guarantee both strong consistency and availability simultaneously. We must choose which guarantee to prioritize depending on the application's requirements.”
13. Practice Questions
1. What does CAP theorem say about a distributed system during a network partition?
2. A database returns stale data rather than rejecting a read during a network partition. Which property is it prioritizing?
3. What happens in eventual consistency?
4. Why is consistency important when assigning one driver to one ride?
5. What is the difference between CAP consistency and ACID consistency?
6. What is a network partition, and how is it different from a server crash?
7. Why is “choose any two” an oversimplification of CAP theorem?
Try answering these questions in your own words. Focus on understanding the trade-off rather than memorizing definitions.
