This article shows you how an API server + front-end application will be built when you use `protobuf-websocket-api`. It can help you to decide if you should use `protobuf-websocket-api` for your next project, and can also be used as a tutorial.

In this example, we will use TypeScript for both front-end and back-end, because it will utilise typed interfaces generated from protobuf. In the front-end, we will use React as the application framework.

We will build a simple login service in this example. It has one feature, which is to tell user if his username or password is correct.

# Create client and server app

Create 2 projects with npm. Install required dependencies for them.

For client:
1. `protobuf-websocket-api`
2. `protobuf-websocket-api-client`
3. `react`
4. `react-dom`

For server:
1. `protobuf-websocket-api`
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
pwa load-schema
```

# Write APIs

At your server application, create the folder `./src/api`. Inside the folder add a file called `user.ts`.

```TypeScript
/**
 * Core API
 *
 * @package org.sample.services
 */

import * as schema from "protobuf-websocket-api/project/schema";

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

```bash
pwa generate-services
```

```TypeScript
import handleRequest from "protobuf-websocket-api-server";
import * as ws from "ws";

const server = new ws.Server({ port: 23333 });
handleRequest(server);
console.log(`WebSocket server started at port ${port}.`);
```

`./client-sdk` has the API endpoints for client application generated. Copy the content of the folder to the `./src` folder at your client application. You may simply use the API by using them.

# Call the API

In your client application, you can perform an API call by the following code

```TypeScript
import { initConnection } from "protobuf-websocket-api-client";
import { login } from "protobuf-websocket-api-client/project/user";

initConnection("ws://localhost:23333");

const response = await login({
    username: this.state.username,
    password: this.state.password
});
alert(response.message);
```

In the code above, `initConnection` is a function to establish a WebSocket connection with the given URL, `login` is a function from a module.

# Conclusion

From this example, it shows the following advantage When you use `protobuf-websocket-api` in your project.

1. APIs are typed. TypeScript definitions are generated.
2. Functions for front-end to call API endpoints are generated automatically from the server source code.

Those advantages are essential for the collaboration between back-end and front-end development. Typings and generated client SDK can save time for writing API specifications and reading them.
