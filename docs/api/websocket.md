# WebSocket

You can connect to Webhook.site's WebSocket server (`https://ws.webhook.site`) and listen for incoming requests, emails and DNSHooks in your own application. Alternatively, you can use [Webhook.site CLI](/cli.html).

If you listen to a token associated with a Webhook.site account, you must specify an API key. 

## Examples



### JavaScript/node.js

First, install dependencies: `npm install socket.io-client@4`. Node version 18 or greater required.

```javascript title="listen.mjs"
import { io } from "socket.io-client";

// Replace these with your actual API key and token ID
let apiKey = "000-000..."; // Set to null if you have no API Key
let tokenId = "111-111...";

const socket = io("https://ws.webhook.site");

socket.on("connect_error", (err) => {
    console.log("Connection error", err.message);
});

socket.on("disconnect", (reason) => {
    console.log("Disconnected", reason);
});

socket.on("connect", () => {
    socket.emit("subscribe", {
        channel: `private-token.${tokenId}`,
        auth: { headers: apiKey ? { "Api-Key": apiKey } : {} },
    });
    console.log("Subscribed to channel");
});

socket.on("request.created", (channel, data) => {
    console.log(`Received event on channel ${channel}`);
    console.dir(data, { depth: null });
});
```

Save the file and run with `node listen.mjs`. When the Webhook.site URL receives incoming requests, emails and DNSHooks, it will be shown in JSON format.

### Go

First, install dependencies (Go 1.26+):

```bash
go mod init example.com/webhooksite-listen
go get github.com/zishang520/socket.io/clients/socket/v3
```

Save as `main.go` and run with `go run .`

```go
package main

import (
	"encoding/json"
	"fmt"
	"log"

	"github.com/zishang520/socket.io/clients/socket/v3"
)

// Replace these with your actual API key and token ID
var (
	apiKey  = "000-000..."
	tokenId = "111-111..."
)

func main() {
	client, err := socket.Connect("https://ws.webhook.site", nil)
	if err != nil {
		log.Fatal(err)
	}

	client.On("connect_error", func(args ...any) {
		fmt.Println("Connection error:", args[0])
	})

	client.On("disconnect", func(args ...any) {
		fmt.Println("Disconnected:", args[0])
	})

	// "connect" also fires after every automatic reconnect, so we re-subscribe here.
	client.On("connect", func(...any) {
		headers := map[string]any{}
		if apiKey != "" {
			headers["Api-Key"] = apiKey
		}
		client.Emit("subscribe", map[string]any{
			"channel": "private-token." + tokenId,
			"auth":    map[string]any{"headers": headers},
		})
		fmt.Println("Subscribed to channel")
	})

	client.On("request.created", func(args ...any) {
		fmt.Printf("Received event on channel %v\n", args[0])
		data, _ := json.MarshalIndent(args[1], "", "  ")
		fmt.Println(string(data))
	})

	select {} // keep running until killed
}
```

### Java

First, add the dependency `io.socket:socket.io-client:2.1.2` (Java 8+).

Maven:

```xml
<dependency>
  <groupId>io.socket</groupId>
  <artifactId>socket.io-client</artifactId>
  <version>2.1.2</version>
</dependency>
```

Gradle:

```groovy
implementation 'io.socket:socket.io-client:2.1.2'
```

```java
import io.socket.client.IO;
import io.socket.client.Socket;
import org.json.JSONException;
import org.json.JSONObject;

import java.net.URI;

public class Listen {
    // Replace these with your actual API key and token ID
    static String apiKey = "000-000...";
    static String tokenId = "111-111...";

    public static void main(String[] args) throws Exception {
        JSONObject headers = new JSONObject();
        if (!apiKey.isEmpty()) {
            headers.put("Api-Key", apiKey);
        }
        JSONObject subscription = new JSONObject()
                .put("channel", "private-token." + tokenId)
                .put("auth", new JSONObject().put("headers", headers));

        Socket socket = IO.socket(URI.create("https://ws.webhook.site"));

        socket.on(Socket.EVENT_CONNECT_ERROR, a -> System.out.println("Connection error: " + a[0]));

        socket.on(Socket.EVENT_DISCONNECT, a -> System.out.println("Disconnected: " + a[0]));

        // "connect" also fires after every automatic reconnect, so we re-subscribe here.
        socket.on(Socket.EVENT_CONNECT, a -> {
            socket.emit("subscribe", subscription);
            System.out.println("Subscribed to channel");
        });

        // The event arrives with two arguments: the channel name and the data.
        socket.on("request.created", a -> {
            System.out.println("Received event on channel " + a[0]);
            try {
                System.out.println(((JSONObject) a[1]).toString(2));
            } catch (JSONException e) {
                System.out.println(a[1]);
            }
        });

        socket.connect();
        Thread.currentThread().join(); // Keep running until killed
    }
}
```

### PHP

First, install dependencies: `composer require elephantio/elephant.io:^4.0` (PHP 7.4+). Save as `listen.php` and run with `php listen.php`.

Elephant.io has no event callbacks or automatic reconnect, so the example uses a blocking receive loop and reconnects itself when the connection drops.

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use ElephantIO\Client;

// Replace these with your actual API key and token ID
$apiKey = "000-000...";
$tokenId = "111-111...";

while (true) {
    $client = Client::create('https://ws.webhook.site', ['client' => Client::CLIENT_4X]);

    try {
        $client->connect();
    } catch (Throwable $e) {
        echo "Connection error: {$e->getMessage()}\n";
        sleep(5);
        continue;
    }

    // Subscribe after every (re)connect
    $client->emit('subscribe', [
        'channel' => "private-token.$tokenId",
        'auth' => ['headers' => $apiKey ? ['Api-Key' => $apiKey] : new stdClass()],
    ]);
    echo "Subscribed to channel\n";

    try {
        while (true) {
            // "request.created" carries two arguments: channel and data
            if ($packet = $client->wait('request.created')) {
                [$channel, $data] = $packet->args;
                echo "Received event on channel $channel\n";
                echo json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES), "\n";
            }
        }
    } catch (Throwable $e) {
        echo "Disconnected: {$e->getMessage()}\n";
        sleep(1);
    }
}
```

### C#

First, install dependencies: `dotnet add package SocketIOClient --version 3.1.2` (.NET 6+). Put the code in `Program.cs` of a console project and run with `dotnet run`.

```csharp
using System.Text.Json;
using SocketIOClient;

// Replace these with your actual API key and token ID
var apiKey = "000-000...";
var tokenId = "111-111...";

var client = new SocketIOClient.SocketIO("https://ws.webhook.site");

client.OnError += (_, error) => Console.WriteLine($"Connection error: {error}");
client.OnDisconnected += (_, reason) => Console.WriteLine($"Disconnected: {reason}");

// OnConnected also fires after every automatic reconnect, so we re-subscribe here.
client.OnConnected += async (_, _) =>
{
    var headers = new Dictionary<string, string>();
    if (!string.IsNullOrEmpty(apiKey)) headers["Api-Key"] = apiKey;

    await client.EmitAsync("subscribe", new
    {
        channel = $"private-token.{tokenId}",
        auth = new { headers }
    });
    Console.WriteLine("Subscribed to channel");
};

client.On("request.created", response =>
{
    var channel = response.GetValue<string>(0);
    var data = response.GetValue<JsonElement>(1);
    Console.WriteLine($"Received event on channel {channel}");
    Console.WriteLine(JsonSerializer.Serialize(data, new JsonSerializerOptions { WriteIndented = true }));
});

await client.ConnectAsync();
await Task.Delay(Timeout.Infinite);
```

### Swift

First, add the dependency to `Package.swift` (Swift 5.9+, macOS 10.15+):

```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "Listen",
    platforms: [.macOS(.v10_15)],
    dependencies: [
        .package(url: "https://github.com/socketio/socket.io-client-swift", from: "16.1.1"),
    ],
    targets: [
        .executableTarget(
            name: "Listen",
            dependencies: [.product(name: "SocketIO", package: "socket.io-client-swift")]
        ),
    ]
)
```

Save as `Sources/Listen/main.swift` and run with `swift run Listen`.

```swift
import Foundation
import SocketIO

// Replace these with your actual API key and token ID
let apiKey = "000-000..."
let tokenId = "111-111..."

setvbuf(stdout, nil, _IOLBF, 0) // line-buffer output, even when redirected

// .version(.three) (the default) speaks the Socket.IO v3/v4 protocol.
let manager = SocketManager(socketURL: URL(string: "https://ws.webhook.site")!, config: [.version(.three)])
let socket = manager.defaultSocket

socket.on(clientEvent: .error) { data, _ in
    print("Connection error", data)
}

socket.on(clientEvent: .disconnect) { data, _ in
    print("Disconnected:", data)
}

// "connect" also fires after every automatic reconnect, so we re-subscribe here.
socket.on(clientEvent: .connect) { _, _ in
    socket.emit("subscribe", [
        "channel": "private-token.\(tokenId)",
        "auth": ["headers": apiKey.isEmpty ? [:] : ["Api-Key": apiKey]],
    ])
    print("Subscribed to channel")
}

socket.on("request.created") { data, _ in
    guard data.count >= 2, let channel = data[0] as? String else { return }
    print("Received event on channel \(channel)")
    if let json = try? JSONSerialization.data(withJSONObject: data[1], options: [.prettyPrinted, .withoutEscapingSlashes]) {
        print(String(decoding: json, as: UTF8.self))
    }
}

socket.connect()
RunLoop.main.run()
```


### Python

First, install dependencies: `pip install "python-socketio[client]"`

```python
import socketio
import pprint

api_key = '000-000...'
token_id = '111-111...'

# Create a Socket.IO client
sio = socketio.Client()

@sio.event
def disconnect():
    print("Disconnected from server")

@sio.event
def connect():
    sio.emit("subscribe", {
        "channel": f'private-token.{token_id}',
        "auth": {
            "headers": {
                "Api-Key": api_key
            }
        }
    })
    print(f"Subscribed to channel")

@sio.on("request.created")
def on_message(channel, data):
    print(f"Received event on channel {channel}")
    pprint.pprint(data)

# Connect with headers for authentication
sio.connect(
    'https://ws.webhook.site',
    transports=['websocket']
)

# Keep the script running
sio.wait()

```

### Rust

First, install dependencies: `cargo add rust_socketio@0.6 serde_json` (or add `rust_socketio = "0.6"` and `serde_json = "1"` under `[dependencies]` in `Cargo.toml`). Save as `src/main.rs` and run with `cargo run`.

```rust
use rust_socketio::{ClientBuilder, Payload, RawClient};
use serde_json::json;

// Replace these with your actual API key and token ID
const API_KEY: &str = "000-000...";
const TOKEN_ID: &str = "111-111...";

fn main() {
    let _client = ClientBuilder::new("https://ws.webhook.site")
        .reconnect_on_disconnect(true)
        .on("error", |err, _| eprintln!("Connection error: {:?}", err))
        .on("close", |_, _| println!("Disconnected"))
        // "open" also fires after every automatic reconnect, so we re-subscribe here.
        .on("open", |_, socket: RawClient| {
            let headers = if API_KEY.is_empty() {
                json!({})
            } else {
                json!({ "Api-Key": API_KEY })
            };
            socket
                .emit(
                    "subscribe",
                    json!({
                        "channel": format!("private-token.{TOKEN_ID}"),
                        "auth": { "headers": headers },
                    }),
                )
                .expect("Failed to subscribe");
            println!("Subscribed to channel");
        })
        // The event arrives with two arguments: the channel name and the data.
        .on("request.created", |payload, _| {
            if let Payload::Text(args) = payload {
                println!("Received event on channel {}", args[0].as_str().unwrap_or_default());
                println!("{}", serde_json::to_string_pretty(&args[1]).unwrap());
            }
        })
        .connect()
        .expect("Connection failed");

    // Keep running until killed
    loop {
        std::thread::park();
    }
}
```
