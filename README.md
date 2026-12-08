# TCP Chat Room

A lightweight, multi-threaded TCP chat room built in Python using `socket` and `threading`, with colored terminal output on the client side via `colored`.

## Features
- **Multi-client TCP broadcasting:** Spawns a dedicated server thread per connected client and forwards messages to all active connections.
- **Nickname handshake:** Prompts users for a nickname on launch and announces joins and departures.
- **Styled terminal messages:** Formats incoming chat messages in the client terminal using `colored`.

## Project Structure
- `server.py` — Listens for incoming TCP connections, registers nicknames, and broadcasts messages to connected clients.
- `client.py` — Connects to the server, listens for incoming messages on a background thread, and sends user input.
- `README.md` — Project overview and setup instructions.

## Setup & Usage

1. **Install dependencies**
   ```bash
   pip install colored
