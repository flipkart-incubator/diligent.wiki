Welcome to the Diligent wiki!

Diligent is a tool we created at Flipkart for generating specific workloads for our SQL databases, so that we can study the performance characteristics of the DB under specific conditions.

There are several benchmark definitions and tools out there such as YCSB, TPCC, HammerDB and more. While these tools are useful, we had some specific needs for which we needed a good tool:
- Ability to get answer to questions such as: "What is the difference in read latency when we lookup by primary key vs a unique secondary key?", "What is the increase in write latency introduced by adding a secondary index?"
- Ability to simulate the workload of a prototypical application which uses secondary indexes and transactions
- Ability to simulate the workload of a horizontally scaled application with many nodes
- Ability to simulate large datasets (order of TBs)
- Ability observe the throughput and latency graph as the workload runs for a longer time, not just see the summarised stats for a run

Diligent was created to address these needs and more.

Diligent may be able to help you answer some such questions about your SQL DB that is harder to do with other tools. Hope you find it useful!