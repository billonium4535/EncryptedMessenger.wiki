# MainActivity.java

**Purpose:**  
Handles the **main encrypted chat screen**.  
Connects to the server, sends encrypted messages, and decrypts incoming ones.

---

## Key Features
- Connects to chat server via sockets  
- Derives encryption key using `EncryptionHelper`  
- Encrypts outgoing messages before sending  
- Decrypts and displays incoming messages  
- Reconnects automatically if disconnected  
- Handles back press and exit button gracefully  

---

## Important Classes & Functions

### `onCreate`
- Retrieves login data from `Intent`  
- Derives encryption key  
- Starts connection thread  
- Configures UI (send, exit buttons)  

### `connectToServer`
Establishes socket connection, sets up reader/writer, listens for messages.  

### `sendEncrypted(plaintext)`
Encrypts and sends a user message (runs in a thread).  

### `handleIncoming(line)`
Decrypts and displays incoming protocol messages.  

### `appendMessage(message)`
Appends text to chat box and auto-scrolls.  

### `onDestroy`
Ensures socket is closed when activity ends.  

---

## Flow
1. User enters a chat room (via LoginActivity).  
2. App derives **room key** and connects to server.  
3. Messages typed → `sendEncrypted` encrypts & sends.  
4. Messages received → `handleIncoming` decrypts & displays.  
5. Disconnect/reconnect logic ensures stability.  
