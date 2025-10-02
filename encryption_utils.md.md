# encryption_utils.py

**Purpose:**  
Handles **encryption and decryption** of messages.

---

## Key Features
- Derives symmetric room keys from room + passphrase  
- Encrypts messages with ChaCha20-Poly1305  
- Decrypts and validates messages before display  

---

## Important Classes & Functions
- `derive_room_key(room, passphrase)` – Generates a shared symmetric key.  
- `encrypt(key, plaintext)` – Encrypts a message and returns ciphertext.  
- `decrypt(key, ciphertext)` – Decrypts a message and returns plaintext.  

---

## Flow
1. When user connects → derive room key using room + password  
2. Messages are encrypted with this key before sending  
3. Received messages are decrypted with the same key  
