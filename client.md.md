# client.py

**Purpose:**  
Handles the **networking and encryption layer** for connecting to the server.

---

## Key Features
- Connects to the server (TCP sockets)  
- Sends & receives encrypted messages  
- Reconnects automatically if disconnected  
- Uses [`/encryption_utils.py`](encryption_utils.md) for encryption/decryption  


---

## Important Classes & Functions
### `Client`
Main networking class.

**Methods:**
- `send_line(self, prefix, payload_b64)` – Low-level send wrapper.  
- `receiver(self)` – Background thread to continuously receive/decrypt messages.  
- `connect(name, room, passphrase)` – Connects to server, derives room key.  
- `_start_reconnect_loop(self)` – Handles automatic reconnection attempts.  
- `send_message(self, message)` – Encrypts and sends messages.  
- `disconnect(self)` – Closes socket and stops reconnect attempts.  

---

## Flow
1. GUI calls `Client.connect()` with user credentials  
2. Client spawns a thread that listens for server messages (`receiver`)  
3. On disconnect, attempts reconnection automatically  
4. Messages are encrypted before sending and decrypted on receive  