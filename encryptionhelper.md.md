# EncryptionHelper.java

**Purpose:**  
Provides **cryptographic utilities** for secure end-to-end chat.  
Handles key derivation, encryption, and decryption using **scrypt** and **ChaCha20-Poly1305 AEAD**.

---

## Key Features
- Derives per-room **32-byte symmetric keys** from room + passphrase  
- Encrypts messages using **ChaCha20-Poly1305**  
- Decrypts incoming ciphertexts back to plaintext  
- Uses **Base64 encoding** for safe transmission  

---

## Important Classes & Functions

### `deriveRoomKey(room, passphrase)`
Derives a 32-byte key from a room name and passphrase using scrypt.  

### `encrypt(key, plaintext, aad)`
Encrypts a plaintext with ChaCha20-Poly1305, using **nonce + ciphertext + tag** format.  
Returns a Base64 string.  

### `decrypt(key, payloadB64, aad)`
Decrypts a Base64-encoded payload previously encrypted with `encrypt`.  

---

## Flow
1. **Key derivation**  
   - User enters room + passphrase.  
   - `deriveRoomKey` generates a symmetric key via scrypt.  

2. **Encryption**  
   - Plaintext is encrypted with ChaCha20-Poly1305.  
   - Nonce (12B) + ciphertext + tag are combined and Base64-encoded.  

3. **Decryption**  
   - Payload is Base64-decoded.  
   - Nonce and ciphertext are split.  
   - ChaCha20-Poly1305 decrypts, verifying authentication.  
