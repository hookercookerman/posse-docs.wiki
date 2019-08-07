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

### . Generating Schema for GraphQL

Generating TypeScript types from a GraphQL schema
One of the most powerful features offered by GraphQL is introspection. The ability to understand the structure of an entire API through a single query. The kind people at Apollo provide a library called graphql-tools which, given an endpoint, converts a schema into an equivalent JSON interpretation.
Once you have a JSON file, you can use GraphQL Code Generator, alongside its TypeScript plugin, to generate a TypeScript definition (d.ts) file from the schema.json file.
The downside of the tools above is that they rely on a running instance of the server. It’s annoying to have to remember to start the server everytime we want to regenerate the types; so we created a (slightly primitive)bash script to “automate” the process.
Spin up a server in a background processs.
Introspect the schema and generate the schema.json file.
Kill the server.
Generate TypeScript definitions from the schema.json file.

```zsh
#!/usr/bin/env bash

ROOT_DIR='.'
PORT='9898'

yarn
yarn run build:js

PORT=$PORT yarn run start:dev &
SERVER_PID=$!

sleep 1s

${ROOT_DIR}/node_modules/.bin/apollo-codegen introspect-schema \
  http://localhost:${PORT} \
  --output schema.json \
  --header 'Authorization: Bearer [INSERT_TOKEN_HERE]'

kill -9 $SERVER_PID
kill -9 $(lsof -t -i:${PORT})

sleep 2s

yarn run generate-gql-types

exit 0
```
### . Generating Proto and ts definitions

```zsh
#!/usr/bin/env bash
PROTO_IMPORT_DIR="./proto/$1"
GEN_OUT_DIR="./src/client/$1/__generated__"

# Create the generated output dir if it doesn't exist
if [ ! -d "$GEN_OUT_DIR" ]; then
  mkdir -p ${GEN_OUT_DIR}
fi

FILE_PATHS='./proto/$1/*.proto ./proto/$1/**/*.proto ./proto/$1/**/**/*.proto'

# Generate JavaScript
grpc_tools_node_protoc \
  --js_out=import_style=commonjs,binary:${GEN_OUT_DIR} \
  --grpc_out=${GEN_OUT_DIR} \
  --plugin=protoc-gen-grpc=`which grpc_tools_node_protoc_plugin` \
  -I ${PROTO_IMPORT_DIR} \
  ${FILE_PATHS}

# Generate TypeScript definitions
grpc_tools_node_protoc \
  --plugin=protoc-gen-ts=./node_modules/.bin/protoc-gen-ts \
  --ts_out=${GEN_OUT_DIR} \
  -I ${PROTO_IMPORT_DIR} \
  ${FILE_PATHS}
```