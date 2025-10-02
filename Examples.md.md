# Examples

1. [Android](#1-android)  
2. [Windows](#2-windows)  
2.1. [client.py](#21-clientpy)  
2.2. [client_gui.py](#22-client_guipy)  
2.3. [encryption_utils.py](#23-encryption_utilspy)  
2.4. [helper_functions.py](#24-helper_functionspy)  
2.5. [config_reader.py](#25-config_readerpy)  

---

## 1. Android

---

## 2. Windows

### 2.1. client.py
```python
client = Client(SERVER_IP, SERVER_PORT, MESSAGE_CALLBACK, STATUS_CALLBACK)
client.connect(username, room, password)
client.send_message(message)
client.disconnect()
```

### 2.2. client_gui.py
```python
EncryptedMessengerGUI(chat_window, username, room, password, deiconify)
```

### 2.3. encryption_utils.py
```python
key = derive_room_key(room, passphrase)
b64_payload = encrypt(key, plaintext.encode("utf-8"))
plaintext = decrypt(key, payload_b64).decode("utf-8", errors="replace")
```

### 2.4. helper_functions.py
```python
ToolTip(exit_button, "Back to login")
print(input_validate("John123", "username"))   # True
print(length_validate("John123", 20))          # True
print(input_validate("John123!", "username"))  # False
print(length_validate("John123", 2))           # False
```

### 2.5. config_reader.py
```python
SERVER_IP = config_parser("./Config/client_config.ini", "DEFAULT", "IP_ADDRESS")
SERVER_PORT = config_parser("./Config/client_config.ini", "DEFAULT", "PORT")
GUI_TITLE = config_parser("./Config/client_config.ini", "GUI", "TITLE")
```

---
