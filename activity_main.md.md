# activity_main.xml

**Purpose:**  
Defines the main encrypted chat screen layout where users send and receive messages.

---

## Key Features
- Room name + connection status bar
- Scrollable chat box
- Input field and send button at bottom
- Exit button to leave chat

---

## Important Classes & Functions
### Top Bar
- `exitButton` → Closes chat (`@string/exit_chat`)
- `roomNameText` → Displays current room (`@string/room_name_placeholder`)
- `connectionStatusText` → Connection indicator (`@string/connection_status_placeholder`)

### Chat Area
- `ScrollView` → Ensures chat scrolls properly
- `chatBox` → Displays conversation history

### Bottom Bar
- `inputBox` → Where users type messages (`@string/hint_send_message`)
- `sendButton` → Sends input text (`@string/send_button`)

---

## Flow
1. When entering chat, room + status shown at top.
2. Messages appear in `chatBox` inside `ScrollView`.
3. User types in `inputBox`, presses Send.
4. Exit button closes chat and returns to login screen.
