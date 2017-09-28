This article shows you how an API server + front-end application will be built when you use `protobuf-websocket-api`. It can help you to decide if you should use `protobuf-websocket-api` for your next project, and can also be used as a tutorial.

In this example, we will use TypeScript for both front-end and back-end, because it will utilise typed interfaces generated from protobuf. In the front-end, we will use React as the application framework.

We will build a simple login service in this example. It has one feature, which is to tell user if his username or password is correct.

# Create client and server app

Create 2 projects with npm. Install required dependencies for them.

For client:
1. `protobuf-websocket-api-cli`
2. `protobuf-websocket-api-client`
3. `react`
4. `react-dom`

For server:
1. `protobuf-websocket-api-cli`
2. `protobuf-websocket-api-server`
3. `ws`

# Prepare the schemas

Create a folder somewhere and create a file called `api.proto` inside it. The name of the folder and the file can be customised. There is no special restriction for them. In this protobuf file, we will define a request and response messages. You may define other messages other than requests and responses if you need to when your application grows larger.

```protobuf
syntax = "proto3";

package org.simple.api;

message LoginRequest {
  required string username = 1;
  required string password = 2;
}

message LoginResponse {
  required int64 error = 1;
  string message = 2;
}

```

After defining the protobuf, we will run the following command in both client and server application. You can put this command as a script inside your `package.json` file.

```bash
pwa generate-schema ./path-to-the-protobuf-folder/
```

# Write APIs

At your server application, create the folder `./src/api`. Inside the folder add a file called `user.ts`.

```TypeScript
import * as schema from "../../schema";

/**
 * @api login
 * @request org.simple.api.LoginRequest
 * @response org.simple.api.LoginResponse
 */
export function login(request: schema.org.simple.api.ILoginRequest): schema.org.simple.api.ILoginResponse {
    if (request.username == "ivor" && request.password == "123") {
        return {
            error: 0,
            message: "Hello Ivor!"
        };
    }
    return {
        error: 1,
        message: "Incorrect username or password."
    };
}
```

Run the following script inside the server application. It will generate a file `./src/server.ts` and a folder `./client-sdk`.

```bash
pwa generate-schema ./path-to-the-protobuf-folder/
```

`./src/server.ts` has the necessary endpoint definitions for your API server. You can now create a WebSocket server by the following script.

```TypeScript
import handleRequest from "protobuf-websocket-api-server";
import { handlers, endpoints } from "./server";
import * as ws from "ws";

const server = new ws.Server({ port: 23333 });
handleRequest(server, handlers, endpoints);
console.log(`WebSocket server started at port ${port}.`);
```