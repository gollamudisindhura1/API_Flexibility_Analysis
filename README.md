# API Flexibility Analysis - LAB 2

1. The Over-fetching Problem: In your own words, explain the concepts of “over-fetching” and “under-fetching” in the context of a REST API. How does GraphQL’s query language inherently solve this problem?
- In a REST API, each endpoint returns a fixed set of data. Sometimes the frontend does not need all that data, but the API still sends it. This is called over-fetching. For example, if an endpoint returns user details along with address and settings, but the page only needs the username, extra data is wasted.
- Under-fetching happens when one request is not enough. The frontend may need to call multiple endpoints to get all the data it needs. For example, one request to get a project and another request to get tasks for that project. This increases network calls and slows down the app.
- GraphQL solves both problems by allowing the client to ask for exactly what it needs. The frontend sends a query that clearly lists the fields it wants. No extra data is sent, and no extra requests are needed. Everything can be fetched in a single request.


2. Endpoint and Schema Philosophy: Compare the endpoint structure of a typical REST API with that of a GraphQL API. How does GraphQL’s strongly-typed schema benefit frontend developers?
- In a REST API, there are many endpoints. Each endpoint usually represents a resource, like /users, /projects, or /tasks. The frontend must know which endpoint to call and what data it will return. If the backend changes the response, the frontend can break.
- GraphQL uses a single endpoint, usually /graphql. Instead of many endpoints, it uses a strongly-typed schema. The schema defines what data exists and how it is related. Frontend developers can see all available data and fields in advance.
- This schema helps frontend developers because it is very clear and predictable. Tools can auto-suggest fields and show errors early. This makes development faster and reduces bugs caused by wrong API usage.


3. Caching and Complexity: Caching is often cited as a major advantage of REST. Explain why caching is simpler in REST compared to GraphQL. What is a use case where the flexibility of GraphQL might outweigh its caching complexity?
- Caching is simpler in REST because each endpoint has a fixed URL. Browsers and tools can easily cache responses based on that URL. For example, a request to /projects/1 will always return the same type of data.
- GraphQL is harder to cache because all requests go through one endpoint and each query can be different. This makes traditional caching less effective and requires extra tools or logic.
- GraphQL is very useful when the app has complex data needs. For example, dashboards or mobile apps where performance matters and network calls should be minimized. In these cases, the flexibility of GraphQL is worth the extra complexity.