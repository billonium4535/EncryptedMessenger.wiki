# Examples

1. [Android](#1-android)  
2. [Config](#2-config)  
3. [Windows](#3-windows)  
3.1. [client.py](#31-clientpy)  
3.2. [client_gui.py](#32-client_guipy)  
3.3. [encryption_utils.py](#33-encryption_utilspy)  
3.4. [helper_functions.py](#34-helper_functionspy)  
4. [Server](4-server)  

---

## 1. Android

---

## 2. Config

---

## 3. Windows

### 3.1. client.py
```python
client = Client(SERVER_IP, SERVER_PORT, MESSAGE_CALLBACK, STATUS_CALLBACK)
client.connect(username, room, password)
client.send_message(message)
client.disconnect()
```

### 3.2. client_gui.py
```python
EncryptedMessengerGUI(chat_window, username, room, password, on_close=self.root.deiconify)
```

### 3.3. encryption_utils.py
```python
key = derive_room_key(room, passphrase)
b64_payload = encrypt(key, plaintext.encode("utf-8"))
plaintext = decrypt(key, payload_b64).decode("utf-8", errors="replace")
```

### 3.4. helper_functions.py
```python
ToolTip(exit_button, "Back to login")
print(input_validate("John123", "username"))   # True
print(length_validate("John123", 20))          # True
print(input_validate("John123!", "username"))  # False
print(length_validate("John123", 2))           # False
```

---

## 4. Server
