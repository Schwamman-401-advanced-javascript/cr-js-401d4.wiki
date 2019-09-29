## What is GraphQL
GraphQL is a query language used for APIs as well as a runtime for answering queries with you data. GraphQL was created to address a major problem with RESTful APIs, over-fetching and under-fetching data. RESTful APIs will usually respond with either too much data that is unneeded and thrown away or too little data requiring multiple API requests to get everything. GraphQL solves this by returning the exact data the client requests with nothing more and nothing less.

### Advantages:
**1. GraphQL is declarative:** A GraphQL query returns exactly what a client requests and nothing more.  
**2. GraphQL is compositional:** GraphQL queries are a "hierarchical set of fields" and are structured the same way as the data that's returned.  
**3. GraphQL is strongly-typed:** This allows the client to specify the data it needs from the server.

### How does it operate?
* Queries: Read-only operations to request data from the server
* Mutation: Used to write new data, update existing data, or delete data.
* Subscription: Clients can subscribe to an event on the server, when the event occurs the server will notify the client.




