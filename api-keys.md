# API Keys

API keys are used to authenticate with the insulalabs.io platform when using the Data API or Events API. They allow you to interact with the insi cluster being developed by Insula Labs, LLC in New York city.

Each API key is tied to a specific **Entity**, which acts as a secure data scope for your application. All data operations are automatically namespaced to this Entity, ensuring that data from one application is completely isolated from another. For a deeper understanding of this model, please see the [Core Concepts](/#documentation/core-concepts.md) documentation.

Go to `Keys -> Create New API Key` to create a key. When created, make sure you copy it and save it to a safe place. 

This API key is how you can access the cluster by utilizing it in an `insi` configuration (golang) or by supplying it to another library to leverage the cluster's abilities.

## Golang Example:

```golang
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

	slog.SetDefault(logger)

	insiCfg := &client.Config{
		// The logger for the client
		Logger: logger.WithGroup("insi-client"),
		// When selecting a node for the first operation we can change how we select the node
		ConnectionType: client.ConnectionTypeDirect,
		// For using the insulalabs.io domain, keep this false to ensure the connection is secure
		SkipVerify: false,
		// Enables "follow the leader" stickyness which may be ideal when write heavy
		EnableLeaderStickiness: true,
		// The api key from your dashboard
		ApiKey: os.Getenv("INSULA_API_KEY"),
		Endpoints: []client.Endpoint{
			{
				// The public binding for the node (where your key is allowed to read and write)
				PublicBinding: "red.insulalabs.io:443",
				// The private binding for the node (where your key is NOT allowed to operate, but is used internally)
				PrivateBinding: "red.insulalabs.io:444",
				// The client domain
				ClientDomain: "red.insulalabs.io",
				// The logger for the node
				Logger: logger.WithGroup("red.insulalabs.io"),
			},
			{
				PublicBinding:  "blue.insulalabs.io:443",
				PrivateBinding: "blue.insulalabs.io:444",
				ClientDomain:   "blue.insulalabs.io",
				Logger:         logger.WithGroup("blue.insulalabs.io"),
			},
			{
				PublicBinding:  "green.insulalabs.io:443",
				PrivateBinding: "green.insulalabs.io:444",
				ClientDomain:   "green.insulalabs.io",
				Logger:         logger.WithGroup("green.insulalabs.io"),
			},
		},
	}

	insiClient, err := client.NewClient(insiCfg)
	if err != nil {
		logger.Error("Failed to create insi client", "error", err)
		os.Exit(1)
	}

	if _, err := insiClient.Ping(); err != nil {
		logger.Error("Failed to ping insi client", "error", err)
		os.Exit(1)
	}
}
```

## Using with cURL

You can also interact with the Insi API directly using tools like `curl`. You must pass your API key in the `Authorization` header with each request.

Heres an example of how to set a key-value pair in the persistent Value Store:

```bash
curl -X POST \
  https://red.insulalabs.io/db/api/v1/set \
  -H "Content-Type: application/json" \
  -H "Authorization: YOUR_API_KEY_HERE" \
  -d '{
    "key": "my-key",
    "value": "my-value"
  }'
```

Remember to replace `YOUR_API_KEY_HERE` with your actual API key from the dashboard. You can use any of the available database nodes (`db-0`, `db-1`, or `db-2`).