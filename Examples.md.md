# Examples

1. [Windows](#1-windows)  
1.1. [client.py](#11-clientpy)  
1.2. [client_gui.py](#12-client_guipy)  
1.3. [encryption_utils.py](#13-encryption_utilspy)  
1.4. [helper_functions.py](#14-helper_functionspy)  

---

## 1. Windows

### 1.1. client.py
```python
client = Client(SERVER_IP, SERVER_PORT, MESSAGE_CALLBACK, STATUS_CALLBACK)
client.connect(username, room, password)
client.send_message(message)
client.disconnect()
```

### 1.2. client_gui.py
```python
EncryptedMessengerGUI(chat_window, username, room, password, on_close=self.root.deiconify)
```

### 1.3. encryption_utils.py
```python
key = derive_room_key(room, passphrase)
b64_payload = encrypt(key, plaintext.encode("utf-8"))
plaintext = decrypt(key, payload_b64).decode("utf-8", errors="replace")
```

### 1.4. helper_functions.py
```python
ToolTip(exit_button, "Back to login")
print(input_validate("John123", "username"))   # True
print(length_validate("John123", 20))          # True
print(input_validate("John123!", "username"))  # False
print(length_validate("John123", 2))           # False
```
