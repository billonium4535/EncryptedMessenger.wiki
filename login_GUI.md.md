# login_GUI.py

**Purpose:**  
Handles the **login window** where users enter their username, room, and password.

---

## Key Features
- Username validation (`A-Z`, `a-z`, `0-9`, max length 20)  
- GUI styling and layout  
- Launches `EncryptedMessengerGUI` (chat window) on successful login  

---

## Important Classes & Functions
### `LoginGUI`
Main class that builds and manages the login window.  

**Methods:**  
- `__init__(self, root)` – Creates labels, entry fields, and the connect button.  
- `unfocus_all(self, event)` – Removes focus when clicking outside input fields.  
- `connect(self)` – Validates inputs, then launches the chat window.  

---

## Flow
1. User enters username, room, and password  
2. Input validation checks  
3. If valid → hides login window, opens `EncryptedMessengerGUI`  
