# activity_login.xml

**Purpose:**  
Defines the login screen layout where the user enters their username, room, and passphrase before joining the chat.

---

## Key Features
- App title at top (@string/app_name)  
- Input fields (username, room, password) with proper hints and autofill support  
- Connect button to proceed to MainActivity  

---

## Important Classes & Functions
`TextView (titleText)`  
- Displays app name.
- Centered at the top.

`LinearLayout (inputContainer)`
- Vertical stack of 3 EditText inputs:  
  - `usernameInput` → `@string/hint_username`  
  - `roomInput` → `@string/hint_room`  
  - `passwordInput` → `@string/hint_password (password hidden)`  

`Button (connectButton)`
- Triggers login validation and connection.  
- Label → `@string/connect_button`

---

## Flow
1. User opens the app → sees title and fields.
2. Enters username, room, password.
3. Presses Connect → data validated in `LoginActivity`.
