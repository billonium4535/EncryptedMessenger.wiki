# Examples

1. [Android](#1-android)  
1.1. [EncryptionHelper.java](#11-encryptionhelperjava)  
1.2. [LoginActivity.java](#12-loginactivityjava)  
1.3. [MainActivity.java](#13-mainactivityjava)  
1.4. [ValidationHelper.java](#14-validationhelperjava)  
2. [Windows](#2-windows)  
2.1. [client.py](#21-clientpy)  
2.2. [client_gui.py](#22-client_guipy)  
2.3. [encryption_utils.py](#23-encryption_utilspy)  
2.4. [helper_functions.py](#24-helper_functionspy)  
2.5. [config_reader.py](#25-config_readerpy)  
3. [How to Run](#3-How-to-Run)  
3.1. [Android](#31-Android)  
3.2. [Windows](#32-Windows)  

---

## 1. Android

### 1.1. EncryptionHelper.java
> Demonstrates deriving a room key, encrypting a plaintext message, and decrypting it back.  
```java
byte[] key = EncryptionHelper.deriveRoomKey(room, passphrase);
String payload = EncryptionHelper.encrypt(key, plaintext.getBytes(StandardCharsets.UTF_8), aad);
String decrypted = new String(EncryptionHelper.decrypt(key, payload, aad), StandardCharsets.UTF_8);
```

### 1.2. LoginActivity.java
> Shows how user input is validated and passed into `MainActivity` through an `Intent`.
```java
Intent intent = new Intent(LoginActivity.this, MainActivity.class);
intent.putExtra("USERNAME", username);
intent.putExtra("ROOM", room);
intent.putExtra("PASSWORD", password);
startActivity(intent);
```

### 1.3. MainActivity.java
> Illustrates connecting to the server and handling an incoming encrypted message.
```java
connectToServer();
handleIncoming(encryptedMessage);
```

### 1.4. ValidationHelper.java
> Examples of input validation and length checking for usernames, rooms, and passwords.
```java
ValidationHelper.inputValidate("John123", "username");   // true
ValidationHelper.lengthValidate("John123", 20);          // true
ValidationHelper.inputValidate("John123!", "username");  // false
ValidationHelper.lengthValidate("John123", 2);           // false
```

---

## 2. Windows

### 2.1. client.py
> Creates a client instance, connects to the server, sends a message, and disconnects.
```python
client = Client(SERVER_IP, SERVER_PORT, MESSAGE_CALLBACK, STATUS_CALLBACK)
client.connect(username, room, password)
client.send_message(message)
client.disconnect()
```

### 2.2. client_gui.py
> Initialises the encrypted messenger GUI with user login details.
```python
EncryptedMessengerGUI(chat_window, username, room, password, deiconify)
```

### 2.3. encryption_utils.py
> Shows deriving a key, encrypting plaintext, and decrypting a received payload.
```python
key = derive_room_key(room, passphrase)
b64_payload = encrypt(key, plaintext.encode("utf-8"))
plaintext = decrypt(key, payload_b64).decode("utf-8", errors="replace")
```

### 2.4. helper_functions.py
> Examples of using tooltips and validating user inputs with regex and length checks.
```python
ToolTip(exit_button, "Back to login")
print(input_validate("John123", "username"))   # True
print(length_validate("John123", 20))          # True
print(input_validate("John123!", "username"))  # False
print(length_validate("John123", 2))           # False
```

### 2.5. config_reader.py
> Demonstrates pulling configuration values from `client_config.ini`.
```python
SERVER_IP = config_parser("./Config/client_config.ini", "DEFAULT", "IP_ADDRESS")
SERVER_PORT = config_parser("./Config/client_config.ini", "DEFAULT", "PORT")
GUI_TITLE = config_parser("./Config/client_config.ini", "GUI", "TITLE")
```

---

## 3. How to Run

### 3.1. Android
1. Open the Android project in **Android Studio**.
2. Modify the `build.gradle.kts` file as shown [here](Contributing.md#androidappbuildgradlekts).
3. Connect a physical device or start an emulator.
4. Build and run the app (`Run > Run 'app'`).
5. Use the **LoginActivity** to enter a username, room, and password. The app will validate inputs using `ValidationHelper` before connecting.

### 3.2. Windows
1. Install dependencies:
```bash
pip install -r requirements.txt
```
2. Create the `client_config.ini` file as shown [here](Contributing.md#windowsconfigclient_configini).
3. Run the client:
```bash
python login_GUI.py
```
