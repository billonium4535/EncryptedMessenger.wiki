# helper_functions.py

**Purpose:**  
Provides **helper utilities** for GUI and input validation.  
Includes a tooltip class for Tkinter widgets and reusable validation functions for user input.

---

## Key Features
- Reusable **ToolTip** class for displaying hover hints  
- Regex-based **input validation** for usernames, rooms, and passwords  
- Length validation utility  

---

## Important Classes & Functions

### `ToolTip`
Attaches a tooltip popup to a Tkinter widget.  

**Methods:**  
- `__init__(self, widget, text)` – Binds tooltip to a widget with hover text.  
- `show_tooltip(self, event=None)` – Displays tooltip near the widget.  
- `hide_tooltip(self, event=None)` – Hides tooltip when mouse leaves.  

**Example Usage:**
```python
from helper_functions import ToolTip

exit_button = tk.Button(root, text="X")
ToolTip(exit_button, "Back")
```

### `input_validate(text, validation_type)`
Validates an input against regex.

### `length_validate(text, length)`
Validates an input against the length.

---

## Flow

1. **User interaction**  
   - A user hovers over a widget (e.g., a button).  
   - `ToolTip` detects `<Enter>` / `<Leave>` events and shows or hides a popup window with text.

2. **Input validation**  
   - When a user enters text (e.g., username, room, password), the program calls `input_validate`.  
   - Regex checks ensure only allowed characters (`A–Z`, `a–z`, `0–9`).  

3. **Length validation**  
   - Before submission, `length_validate` confirms the text does not exceed a given limit (e.g., 20 chars).  

4. **Integration**  
   - These functions are typically used in the **login GUI** to ensure usernames, room names, and passwords are valid before connecting.  
   - Tooltips provide inline guidance, while the validation functions prevent invalid input from proceeding.
