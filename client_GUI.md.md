# client_GUI.py

**Purpose:**  
The **chat window** that appears after login.

---

## Key Features
- Displays chat history with scrollback  
- Input box for sending messages  
- Connection status indicator (connected / reconnecting / disconnected)  
- Exit button (`X`) that returns to login or closes app  

---

## Important Classes & Functions
### `EncryptedMessengerGUI`
Main GUI class for chat.  

**Methods:**   
- `update_status(self, status)` – Updates connection status label.  
- `display_message(self, message)` – Schedules new messages for display.  
- `_update_chat_display(self, message)` – Inserts message into chat box.  
- `send_message(self, event=None)` – Sends user input to server.  
- `exit_to_login(self)` – Disconnects client and closes the chat window.  
- `close_window(self)` - Closes the chat window.  

---

## Flow
1. User connects successfully in `login_GUI.py`  
2. Chat window opens with a status bar + chat display  
3. User can send/receive encrypted messages  
4. If disconnected, GUI updates with reconnecting status  
