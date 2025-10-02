# server.py

**Purpose:**  
Implements the **server backend** for EncryptedMessenger.  
The server accepts TCP connections, relays messages between clients, and manages client sessions.

---

## Key Features
- Listens for incoming client connections  
- Spawns a new thread for each client (`handle_client`)  
- Broadcasts messages to all connected clients  
- Removes disconnected clients gracefully  

---

## Important Classes & Functions
### `handle_client(connection, address)`
- Runs in its own thread for each client.  
- Receives data from a client, and broadcasts it to all others.  
- Handles disconnection cleanup.  

### `broadcast(data, connection)`
- Sends received data to all connected clients.  
- If a client fails to receive → closes and removes them from the list.  

### `main()`
- Initializes the server socket on `SERVER_IP` and `SERVER_PORT`.  
- Accepts incoming client connections in a loop.  
- Spawns a new thread running `handle_client` for each client.  

---

## Flow
1. Server starts and begins listening for incoming TCP connections  
2. A client connects → `handle_client` thread is created  
3. Messages received from one client are **broadcasted** to all others  
4. If a client disconnects or errors, it’s removed from the list  

---

## Notes
- Default server settings:  
  - `SERVER_IP = "0.0.0.0"` → accepts connections from all network interfaces  
  - `SERVER_PORT = 23194`  
- `server.listen(2)` limits the backlog (number of unaccepted connections waiting) to 2. This can be adjusted depending on scale but is set for testing.  
- This server **does not encrypt messages**; encryption is handled client-side (`client.py` + `encryption_utils.py`).  

---

## Example Usage
Run the server:
```bash
python server.py
```
Expected output when clients connect:
```bash
Server listening on 0.0.0.0:23194
Client ('127.0.0.1', 53012) connected
Client ('127.0.0.1', 53012) disconnected
```
