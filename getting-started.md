# Getting Started with Insulalabs.io

Welcome to Insulalabs.io! This guide will help you get up and running with our serverless platform for persistent data storage, caching, real-time events, and blob storage.

## What is Insulalabs.io?

Insulalabs.io provides a flexible, serverless platform designed to be the cloud-based backbone for your applications. We're building `insi`, a new distributed database system, and this service allows you to utilize it without having to self-host.

Our primary New York-based cluster hosts multiple services internally for our development processes. The platform provides:
- Persistent key-value storage
- In-memory caching
- Real-time event messaging
- Binary blob storage
- All managed through a simple yet powerful API

## Core Concepts

### The Entity Model

The fundamental unit of data isolation in Insi is the **Entity**. When you sign up for an account on Insulalabs.io, a dedicated Entity is created for you. This Entity:
- Acts as your data workspace
- Has a unique API key for authentication
- Provides complete data isolation from other users
- Has its own resource limits and quotas

All data operations are automatically namespaced to your Entity, ensuring security and preventing data collisions.

## Setting Up Your Account

1. Sign up for an account at insulalabs.io
2. Navigate to your Keys section
3. Create a new API key
4. **Important**: Copy and save your API key immediately - you won't be able to see it again

## API Endpoints

All API endpoints are prefixed with `/db/api/v1` and require authentication via the `Authorization` header with your API key.

The cluster consists of three nodes:
- `red.insulalabs.io:443`
- `blue.insulalabs.io:443`
- `green.insulalabs.io:443`

You can use any node for your requests - the system will automatically redirect write operations to the leader node (when using the smart client, otherwise a redirect code will be returned with the leader node's connection information.)

## Quick Start Examples

### Using cURL

Here's how to store and retrieve data using cURL:

Set a value:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/set \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "my-first-key", "value": "Hello, Insula!"}'
```

Get a value:
```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/get?key=my-first-key" \
  -H "Authorization: $INSULA_API_KEY"
```

**Note**: The `--location-trusted` flag is required for write operations because:
- Only the leader node can accept writes in the Raft cluster
- Other nodes will return a 307 redirect to the leader
- This flag makes curl follow the redirect while preserving the Authorization header

**Note on Special Characters in Keys**: If your key contains special characters like colons (`:`), you may need to URL-encode them in GET requests:

```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/get?key=user%3A123" \
  -H "Authorization: $INSULA_API_KEY"
```

### Using the Go Client

First, install the Go client:

```
go get github.com/InsulaLabs/insi/client
```

Then use it in your application:

```
package main

import (
    "log/slog"
    "os"
    "github.com/InsulaLabs/insi/client"
)

func main() {
    logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelDebug,
    }))

    insiCfg := &client.Config{
        Logger:                 logger.WithGroup("insi-client"),
        ConnectionType:         client.ConnectionTypeDirect,
        SkipVerify:            false, // Keep false for secure connections
        EnableLeaderStickiness: true, // Recommended for write-heavy workloads
        ApiKey:                os.Getenv("INSULA_API_KEY"),
        Endpoints: []client.Endpoint{
            {
                PublicBinding:  "red.insulalabs.io:443",
                PrivateBinding: "red.insulalabs.io:444",
                ClientDomain:   "red.insulalabs.io",
                Logger:         logger.WithGroup("red"),
            },
            {
                PublicBinding:  "blue.insulalabs.io:443",
                PrivateBinding: "blue.insulalabs.io:444",
                ClientDomain:   "blue.insulalabs.io",
                Logger:         logger.WithGroup("blue"),
            },
            {
                PublicBinding:  "green.insulalabs.io:443",
                PrivateBinding: "green.insulalabs.io:444",
                ClientDomain:   "green.insulalabs.io",
                Logger:         logger.WithGroup("green"),
            },
        },
    }

    insiClient, err := client.NewClient(insiCfg)
    if err != nil {
        logger.Error("Failed to create client", "error", err)
        os.Exit(1)
    }

    // Set a value
    err = insiClient.Set("my-key", "my-value")
    if err != nil {
        logger.Error("Failed to set value", "error", err)
    }

    // Get a value
    value, err := insiClient.Get("my-key")
    if err != nil {
        logger.Error("Failed to get value", "error", err)
    } else {
        logger.Info("Retrieved value", "value", value)
    }
}
```

## Data Services

### 1. Value Store (Persistent Storage)

The Value Store provides durable key-value storage that survives restarts.

**Key endpoints:**
- `POST /db/api/v1/set` - Set a key-value pair
- `GET /db/api/v1/get` - Get a value by key
- `POST /db/api/v1/delete` - Delete a key
- `POST /db/api/v1/setnx` - Set if not exists
- `POST /db/api/v1/cas` - Compare and swap
- `POST /db/api/v1/bump` - Atomic increment/decrement
- `GET /db/api/v1/iterate/prefix` - List keys by prefix

**Example cURL commands:**

Set a value:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/set \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "user:123", "value": "{\"name\": \"John Doe\", \"email\": \"john@example.com\"}"}'
```

Get a value:
```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/get?key=user:123" \
  -H "Authorization: $INSULA_API_KEY"
```

Delete a value:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/delete \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "user:123"}'
```

Set if not exists:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/setnx \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "session:abc", "value": "session_data"}'
```

Compare and swap:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/cas \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "counter", "oldValue": "5", "newValue": "6"}'
```

Atomic increment:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/bump \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "counter", "value": "1"}'
```

List keys by prefix:
```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/iterate/prefix?prefix=user:&offset=0&limit=100" \
  -H "Authorization: $INSULA_API_KEY"
```

**Limits:** Maximum 1MB per key and value

### 2. Cache Store (In-Memory Storage)

The Cache Store provides fast, temporary storage for performance-critical data.

**Key endpoints:**
- `POST /db/api/v1/cache/set` - Set a cache value
- `GET /db/api/v1/cache/get` - Get from cache
- `POST /db/api/v1/cache/delete` - Delete from cache
- `POST /db/api/v1/cache/setnx` - Set if not exists
- `POST /db/api/v1/cache/cas` - Compare and swap
- `GET /db/api/v1/cache/iterate/prefix` - List cache keys

**Example cURL commands:**

Set a cache value:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/cache/set \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "cache:user:123", "value": "cached_user_data"}'
```

Get from cache:
```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/cache/get?key=cache:user:123" \
  -H "Authorization: $INSULA_API_KEY"
```

Delete from cache:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/cache/delete \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "cache:user:123"}'
```

List cache keys by prefix:
```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/cache/iterate/prefix?prefix=cache:&offset=0&limit=100" \
  -H "Authorization: $INSULA_API_KEY"
```

**Limits:** Maximum 1MB per key and value

### 3. Blob Store (Binary Storage)

Store larger files and binary data.

**Key endpoints:**
- `POST /db/api/v1/blob/set` - Upload a blob (multipart/form-data)
- `GET /db/api/v1/blob/get` - Download a blob
- `POST /db/api/v1/blob/delete` - Delete a blob
- `GET /db/api/v1/blob/iterate/prefix` - List blob keys

**Example cURL commands:**

Upload a blob:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/blob/set \
  -H "Authorization: $INSULA_API_KEY" \
  -F "key=avatar:123" \
  -F "blob=@/path/to/avatar.jpg"
```

Download a blob:
```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/blob/get?key=avatar:123" \
  -H "Authorization: $INSULA_API_KEY" \
  -o downloaded_avatar.jpg
```

Delete a blob:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/blob/delete \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"key": "avatar:123"}'
```

List blob keys by prefix:
```
curl -X GET \
  "https://red.insulalabs.io/db/api/v1/blob/iterate/prefix?prefix=avatar:&offset=0&limit=100" \
  -H "Authorization: $INSULA_API_KEY"
```

**Note:** Blob size is limited by your total storage quota

### 4. Events (Real-time Pub/Sub)

Publish and subscribe to real-time events using WebSockets.

**Publishing:**
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/events \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{
    "topic": "user-updates",
    "data": {"user_id": 123, "action": "login"}
  }'
```

**Subscribing:**
Connect via WebSocket to: `wss://red.insulalabs.io/db/api/v1/events/subscribe?topic=user-updates`
Include your API key in the Authorization header during the handshake.

**Purging subscriptions:**
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/events/purge \
  -H "Authorization: $INSULA_API_KEY"
```

## Resource Limits

Default limits per API key:
- **Memory Usage**: 250 MB (for cache storage)
- **Disk Usage**: 1 GB (for persistent storage and blobs)
- **Events**: 1,000 per 24-hour period
- **Subscribers**: 100 concurrent WebSocket connections
- **Data Operations**: 25 requests per second
- **Event Operations**: 10 requests per second

When you exceed a limit, the API returns a `400 Bad Request` with headers showing your current usage and limits.

## Working with API Key Aliases

You can create disposable alias keys for use in less secure environments:

Create an alias:
```
curl -X GET \
  https://red.insulalabs.io/db/api/v1/alias/set \
  -H "Authorization: $INSULA_API_KEY"
```

List your aliases:
```
curl -X GET \
  https://red.insulalabs.io/db/api/v1/alias/list \
  -H "Authorization: $INSULA_API_KEY"
```

Delete an alias:
```
curl --location-trusted -X POST \
  https://red.insulalabs.io/db/api/v1/alias/delete \
  -H "Content-Type: application/json" \
  -H "Authorization: $INSULA_API_KEY" \
  -d '{"alias": "ALIAS_TO_DELETE"}'
```

Aliases share the same permissions and limits as your root key but can be revoked without affecting your main key.

## Error Handling

Common error responses:
- `400 Bad Request` - Invalid request or resource limit exceeded
- `401 Unauthorized` - Invalid or missing API key
- `404 Not Found` - Key or resource not found
- `409 Conflict` - Operation failed (e.g., key already exists for SETNX)
- `429 Too Many Requests` - Rate limit exceeded (check Retry-After header)
- `503 Service Unavailable` - Connection limits exceeded

## Best Practices

1. **Security**: Never expose your root API key in client-side code. Use aliases for client applications.

2. **Performance**: 
   - Use the cache for frequently accessed data
   - Enable leader stickiness for write-heavy workloads
   - Use appropriate pagination for iterate operations

3. **Resource Management**:
   - Monitor your usage via the response headers
   - Clean up unused data regularly
   - Use appropriate data stores (cache vs persistent vs blob)

4. **Error Handling**:
   - Implement retry logic with exponential backoff
   - Handle redirects (307/308) for leader changes
   - Check resource limit headers in error responses

## Example: Building a Simple Application

Here's a complete example that demonstrates using multiple features:

```
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "log/slog"
    "os"
    "strings"
    "github.com/InsulaLabs/insi/client"
)

type User struct {
    ID    string `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

func main() {
    // Initialize client (configuration omitted for brevity)
    logger := slog.New(slog.NewTextHandler(os.Stdout, nil))
    
    insiCfg := &client.Config{
        Logger:                 logger,
        ConnectionType:         client.ConnectionTypeDirect,
        SkipVerify:            false,
        EnableLeaderStickiness: true,
        ApiKey:                os.Getenv("INSULA_API_KEY"),
        Endpoints: []client.Endpoint{
            {
                PublicBinding:  "red.insulalabs.io:443",
                PrivateBinding: "red.insulalabs.io:444",
                ClientDomain:   "red.insulalabs.io",
                Logger:         logger.WithGroup("red"),
            },
        },
    }
    
    insiClient, err := client.NewClient(insiCfg)
    if err != nil {
        panic(err)
    }

    // Store user data persistently
    user := User{ID: "123", Name: "John Doe", Email: "john@example.com"}
    userData, _ := json.Marshal(user)
    insiClient.Set("user:123", string(userData))

    // Cache frequently accessed data
    insiClient.SetCache("active_session:123", "session_token_here")

    // Store user avatar as blob
    avatarFile, _ := os.Open("avatar.jpg")
    defer avatarFile.Close()
    insiClient.UploadBlob(context.Background(), "avatar:123", avatarFile, "avatar.jpg")

    // Publish user activity event
    event := map[string]interface{}{
        "user_id": "123",
        "action":  "profile_updated",
    }
    insiClient.PublishEvent("user_activity", event)

    // List all users (by key prefix)
    userKeys, _ := insiClient.IterateByPrefix("user:", 0, 100)
    for _, key := range userKeys {
        userData, _ := insiClient.Get(key)
        fmt.Printf("Found user: %s\n", userData)
    }
}
```

## Next Steps

Now that you're familiar with the basics:

1. Explore the different data models to choose the right storage for your use case
2. Set up monitoring for your resource usage
3. Implement proper error handling and retry logic
4. Consider using aliases for different environments (dev, staging, prod)
5. Join our community for support and updates

Remember: All your data is automatically isolated within your Entity, and the platform handles replication, consistency, and scaling for you. Focus on building your application while we handle the infrastructure!
