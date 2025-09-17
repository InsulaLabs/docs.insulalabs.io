# Core Concepts

The fundamental unit of data isolation in Insi is the **Entity**. Think of an Entity as a dedicated data scope or a workspace for your application. Each Entity you create is assigned a unique API key. All data operations—whether to the Value Store, Cache Store, or Events system—are automatically namespaced to the Entity associated with the API key used for the request.

This model provides several key benefits:

- **Multi-Tenancy**: You can run multiple independent applications on the same Insi cluster, each with its own Entity, without worrying about data collisions.
- **Security**: An API key for one Entity cannot access data belonging to another.
- **Resource Management**: Usage limits (like storage and event quotas) are applied on a per-Entity basis, allowing you to control the resources consumed by each application.

### The Entity Model on Insulalabs.io

When you sign up for an account on insulalabs.io, a dedicated **Entity** is created just for you. This means your user account is your Entity. All the API keys you generate and all the resources you use are tied directly to this single Entity (aliases, if you're familiar with the insi code base.)
Your subscription limits for storage, data transfer, and events are all applied at this level, giving you a clear and secure boundary for your application's data and usage.

## Data Models & HTTP Endpoints

Insi offers three primary data services. All endpoints are prefixed with `/db/api/v1`. All requests to these endpoints must be authenticated by including your API key in the `Authorization` header.

### 1. Value Store (Persistent)

The Value Store provides durable, persistent key-value storage. It's ideal for storing user data, configuration, state, and any other information that needs to survive server restarts.

Note: The maximum key size and value size is a total of `1MB` each (raft limitation)

**Endpoints:**

- `POST /set`: Sets a key-value pair.
- `POST /get`: Retrieves the value for a given key.
- `POST /delete`: Deletes a key-value pair.
- `POST /setnx`: "Set if Not Exists." Sets a key only if it does not already exist.
- `POST /cas`: "Compare and Swap." Updates a key's value only if the current value matches a provided value.
- `POST /bump`: Atomically increments or decrements a numeric value. Flooring at 0.
- `POST /iterate/prefix`: Iterates over keys with a given prefix, returning all keys containing the prefix.

### 2. Blob Store (Persistent)

The Blob Store is designed for storing larger binary data, such as files and images, in the persistent store.

Note: Blobs are NOT limited in size inherently. If the key storing the blob "has room" to store the blob with respect to
their defined size limits, the blob can be uploaded and synchronized across the cluster.

**Endpoints:**

- `POST /blob/set`: Uploads and saves a blob.
- `POST /blob/get`: Retrieves a blob.
- `POST /blob/delete`: Deletes a blob.
- `POST /blob/iterate/prefix`: Iterates over blob keys with a given prefix.

### 3. Cache Store (Volatile)

The Cache Store is a volatile, in-memory key-value store designed for high-speed, temporary data. Data stored in the cache is maintained on restarts utilizing the raft snapshots, but it should still be considered volatile in usage.

Note: The maximum key size and value size is a total of `1MB` each (raft limitation)

**Endpoints:**

- `POST /cache/set`: Sets a key-value pair in the cache.
- `POST /cache/get`: Retrieves a value from the cache.
- `POST /cache/delete`: Deletes a value from the cache.
- `POST /cache/setnx`: Sets a cache key only if it does not already exist.
- `POST /cache/cas`: Compare and swaps a value in the cache.
- `POST /cache/iterate/prefix`: Iterates over cache keys with a given prefix, returning all keys containing the prefix.

### 4. Events (Pub/Sub)

Insi includes a real-time eventing system that allows for powerful publish/subscribe communication patterns. Clients can subscribe to topics and receive messages in real-time as they are published by other clients.

**Endpoints:**

- `POST /events`: Publishes a message to a specific topic.
- `GET /events/subscribe`: Establishes a WebSocket connection to subscribe to a topic. 