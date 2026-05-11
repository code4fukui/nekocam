# nekocam

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A simple, real-time webcam streaming application using Deno and WebSockets.

## How It Works

nekocam allows you to stream video from one browser (the camera) to one or more other browsers (the clients) in real-time. It works by creating streaming groups identified by a URL hash (e.g., `#my-stream`).

- A device navigates to the `/cam.html` page to act as the **camera** for a specific group.
- Other devices navigate to the main `/` page to act as **clients** and view the stream.
- The server manages these groups, starting the camera feed only when the first client connects and stopping it when the last client disconnects to save bandwidth and resources.

## Usage

### 1. Prerequisites

Ensure you have the [Deno runtime](https://deno.land/) installed.

### 2. Run the Server

Clone the repository and run the server from the project root:
```sh
deno run -A server.js
```
The server will start on port 8000 by default. You can specify a different port:
```sh
deno run -A server.js 8080
```

### 3. Start Streaming

To begin, open two different URLs using the same group name (the text after the `#`).

- **Camera URL:** (Open on the device you want to stream from)
  `http://127.0.0.1:8000/cam.html#my-stream`

- **Client URL:** (Open on any device to view the stream)
  `http://127.0.0.1:8000/#my-stream`

Replace `#my-stream` with any unique identifier you choose. The camera and clients must use the same identifier to connect.

## Features

- **Group-Based Streaming:** Use a URL hash (e.g., `#my-stream`) to create isolated streaming rooms.
- **On-Demand Streaming:** The camera automatically starts when the first client connects and stops when the last one leaves, conserving resources.
- **Efficient Data Transfer:** Utilizes WebSockets with [CBOR](https://js.sabae.cc/CBOR.js) encoding for fast, binary message delivery.
- **High-Quality Video:** Streams at 1280x720 with on-the-fly JPEG compression.

## Technical Details

The application uses a WebSocket server to manage communication between the camera and clients. All messages are JavaScript objects encoded into a binary format using CBOR.

**WebSocket Message Protocol:**

- `{ type: "init_cam", group: "group-name" }`: Sent by the camera page to register itself with a group.
- `{ type: "init_client", group: "group-name" }`: Sent by the client page to join a group and view a stream.
- `{ type: "start_cam" }`: Sent by the server to the camera when the first client joins.
- `{ type: "stop_cam" }`: Sent by the server to the camera when the last client leaves.
- `{ type: "cam_image", img: "base64-jpeg-string" }`: Sent by the camera to the server, which then broadcasts it to all clients in the group.

## License

MIT