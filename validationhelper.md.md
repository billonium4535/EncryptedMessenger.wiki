# ValidationHelper.java

**Purpose:**  
Provides **validation utilities** for usernames, rooms, and passwords.  
Ensures consistent regex + length checks across the app.

---

## Key Features
- Regex validation for `username`, `room`, and `password`  
- Length validation against a max limit  

---

## Important Classes & Functions

### `inputValidate(text, validationType)`
Validates input against regex rules.  

### `lengthValidate(text, length)`
Validates input length is below max length.  

---

## Flow
1. LoginActivity requests validation before connecting.  
2. `inputValidate` checks only alphanumeric allowed.  
3. `lengthValidate` ensures inputs ≤ max length (e.g., 20 chars).  
4. If valid → login continues. If not → error shown.  
