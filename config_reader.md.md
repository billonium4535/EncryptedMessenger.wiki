# config_reader.py

**Purpose:**  
Reads in values from `.ini` config files.

---

## Key Features
- Uses Python’s built-in `configparser` to read `.ini` files  
- Provides a `resource_path` function to resolve file paths both:
  - During development (normal file system)  
  - When bundled with **PyInstaller** (inside `_MEIPASS`)  
- Ensures config values are always accessible regardless of environment 

---

## Important Classes & Functions
### `resource_path(relative_path)`
Resolves the correct absolute path to a resource file.  
- If running in a PyInstaller bundle, files are located in `_MEIPASS`  
- Otherwise, it uses the current working directory  

### `config_parser(config_file, config_section, config_key)`
Reads a value from the specified config file.  
- `config_file`: path to the `.ini` file  
- `config_section`: section name in the config file  
- `config_key`: key inside the section to read  

---

## Flow
1. The program requests a config value (e.g., server IP, port, GUI title)  
2. `config_parser` calls `resource_path` to resolve the correct path to the `.ini` file  
3. `configparser.ConfigParser()` loads the file  
4. The requested section and key are returned  

---

## Example Usage
```python
from Config.config_reader import config_parser

SERVER_IP = config_parser("../Config/client_config.ini", "DEFAULT", "IP_ADDRESS")
SERVER_PORT = config_parser("../Config/client_config.ini", "DEFAULT", "PORT")
GUI_TITLE = config_parser("../Config/client_config.ini", "GUI", "TITLE")
```

---

## Sample `client_config.ini`
```ini
[DEFAULT]
IP_ADDRESS = 0.0.0.0
PORT = 5000
ADDITIONAL_AUTHENTICATED_DATA = my-app-v1
MESSAGE_PREFIX = [ENC]

[GUI]
TITLE = Encrypted Messenger
```

This file should be stored in the /Windows/Config/ folder so that config_reader.py can resolve it correctly both in development and in the built executable.
