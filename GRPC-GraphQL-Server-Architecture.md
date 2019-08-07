### . Examples

* https://github.com/m-nathani/graphql-elasticsearch-client

* https://medium.com/attest-engineering/fully-typed-typescript-api-consuming-grpc-and-graphql-5d5ae6b33bf1


### . Basic Project Structure

```zsh
    .
    ├── build/                           # Compiled files
    ├── node_modules/                    # External Dependencies
    ├── proto/                           # Proto files
    │   ├── chicken_service/
    │   │   ├── model/
    │   │   |   └── chicken_model.proto
    │   │   └── chicken_service.proto
    │   └── ...
    ├── src/                             # Source files
    │   ├── api/
    │   │   ├── resolver/                # GraphQL Resolvers
    │   │   ├── schema/                  # GraphQL Schema definition
    │   │   │   ├── __generated__/       # Generated schema types
    │   │   │   └── ...
    │   │   └── transformer/             # Transform service models <-> API models
    │   ├── client/                      # HTTP & gRPC clients
    │   │   └── exmple-client/           # Generated client code
    │   │       ├── __generated__/       # Generated client code
    │   │       ├── transformer/         # Transform client models <-> request/response models
    │   │       ├── model/               # Client models
    │   │       ├── error/               # Client errors
    │   │       └── chicken.ts           # Example client
    │   ├── middleware/                  # Express middleware (E.g. Authentication)
    │   │   ├── authentication.ts
    │   │   └── graphql.ts
    │   ├── service/                     # Consume clients, consumed by resolvers/
    │   │   ├── error/                   # Error types (E.g. Api, service...)
    │   │   ├── model/                   # App models
    │   │   ├── transformer/             # Transform service models <-> client models
    │   │   └── ...
    │   ├── logger.ts                    # Setup logging
    │   └── server.ts                    # Bootstrap server, add middleware (logs, graphql...)
    ├── tools/                           # Generation tools
    └── ...
```
Using Apollo for Contexts in terms of authentication why? not Koa 

```zsh
new ApolloServer({
  typeDefs,
  resolvers,
  context: ({ req }: { req: Request }) => {
    const token = getToken(req)
    
    if (token === null) {
      throw new AuthenticationError('Failed to authenticate user')
    }
    
    return { token }
  },
})
```
