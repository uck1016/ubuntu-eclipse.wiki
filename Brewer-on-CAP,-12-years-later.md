****Summary:****

The paper discusses about the miniature gaps left in the CAP's theorem, the notion that any network shared system can opt for only perfect availability or consistency, led many designers to rethink about the design space and make it more wider. Besides the traditional ACID operated design, BASE (Basically Available Soft state Eventually consistent) was introduced as the first design philosophy which employs high availability and eventually consistent, later on CAP theorem took the front page which led to a lot of confusion between ACID and CAP properties.
1) A in ACID is atomicity whereas it is high availability in CAP theorem.
2) C in ACID means a transaction preserves all the data base rules such as unique keys whereas C in CAP is single copy consistency which is a strict subset of ACID consistency.
The paper also discusses how the scope of availability and consistency, in CAP theorem, is often misunderstood:
1) Scope of availability: If users cannot reach the service at all, there is no choice between A and C, except when part of the service runs on client side (exception know as disconnected operation), it uses client (browser's) persistent storage as availability for data, but, later, it has to recover from long partitions.  
2) Scope of consistency: Within a primary partition it is possible to ensure complete C and A, while outside the partition service is not available.
Thus from a wider point of view, after discerning the relation between the three properties, inferences made by author are:
1) Pragmatically speaking, partition is time bound on communication.
2) Failing to achieve consistency within this time bound implies partition, and thus a choice between C and A.

And therefore, the key challenge lies in managing partitions: the operations to limit while running in partition mode and then performing partition recovery. 
In regard the paper clearly describes the need to limit the operations with the help of few real world examples and the difficulties encountered while performing partition recovery, It also mentions the recent advances such as CRTs (Commutative Replicated data types) and version vectors that were introduced to enable smooth partition recovery.    

**Identify the authors' corporate or academic affiliations.**

1) Author Eric Brewer is a professor of computer science at the university of California, Berkeley and vice   president of infrastructure at Google.
2) Besides receiving a PhD in electrical engineering and computer science from MIT, he helped create USA.gov, the official portal of the federal government.
3) He is also a member of the National Academy of Engineering.
4) And along with his colleagues, in late 1990s, he introduced the design philosophy named BASE (Basically Available Soft state Eventually consistent). 

**Are there any good figures you'd recommend to the class, for the insights they provide?**
Fig 1 in page 26, helps us to understand how the consistency is affected when partition is in course.

**Which other papers on tonight's schedule does this paper most relate to?**


**Does this paper mention and classify any specific NoSQL systems?**
No, it neither mentions nor classifies any specific NoSql systems, but the reader could easily understand that NoSQL systems are classified based on different tuning combinations of consistency and availability.

**Would you say the paper is on the "heavy" side?**
I would say the paper is on the heavy side, because it clearly unveils the risks and challenges involved in building a fast, promising and reliable networked shared system.

**List two questions on this topic that would be appropriate for an exam.**
what is data sharding? 

Horizontal partitioning of data in database is known as data sharding i.e rows of a table in database are held separately (may be on different machines in different localities) where in each such partition is called a shard.

2) What are the two things that a designer should ensure while performing partition recovery ?
 a) Both the state before partition and the state after partition recovery must be consistent.
 b) Compensation should be made for the mistakes incurred during partitioning
Gilbert and Lynch's proof of Brewer's Theorem
Brewer on CAP, 12 years later
