# nekocam with WebSockets
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

- server
> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

## Features
- Realtime camera sharing using WebSockets
- Supports multiple camera groups
- Simple client and server implementation

## Requirements
- Deno runtime

## Usage

### Server
```sh
deno run -A server.js
```

- open to start camera http://127.0.0.1:8000/cam.html#abc
- open to start client http://127.0.0.1:8000/#abc
### Client
- Open `http://127.0.0.1:8000/cam.html#abc` to start camera
- Open `http://127.0.0.1:8000/#abc` to start client

## License
This project is licensed under the [MIT License](LICENSE).
