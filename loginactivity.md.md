# LoginActivity.java

**Purpose:**  
Provides the **login screen** for users to enter their **username, room, and passphrase**.  
Validates inputs and passes them to `MainActivity`.

---

## Key Features
- UI for username, room, and password input  
- Validates input fields with `ValidationHelper`  
- Prevents proceeding with empty/invalid input  
- Starts `MainActivity` with valid credentials  
- Handles **double-back exit** (press back twice to close app)  

---

## Important Classes & Functions

### `onCreate`
Initialises UI, sets click listeners, and sets up back press handler.  

### **Validation logic**
- Empty fields → blocked  
- Regex + length checked via `ValidationHelper`  
- Toast messages shown for invalid inputs  

---

## Flow
1. **User enters credentials** → `username`, `room`, `password`.  
2. **Validation** runs using `ValidationHelper`.  
3. If valid → `Intent` created with extras (`USERNAME`, `ROOM`, `PASSWORD`).  
4. `MainActivity` starts.  
5. Back button requires **two presses** to exit the app.  
