# Contributing
To allow the project to run, some settings and variables need adding/changing.  
[How to run](Examples.md#3-how-to-run) is explained here.

## Android

### `/Android/app/signing.properties.template`
Add your signing properties and rename the file to `signing.properties`.

### `/Android/app/src/main/assets/config.properties.template`
Add your details and rename the file to `config.properties`.

---

## Windows

### `/Windows/Config/client_config.ini`
Create the file `client_config.ini` under `/Windows/Config/`.  
In the file, put the following code. (Changing `PUT_VALUE_HERE` to your values):

```ini
[DEFAULT]
IP_ADDRESS = PUT_VALUE_HERE
PORT = PUT_VALUE_HERE
ADDITIONAL_AUTHENTICATED_DATA = PUT_VALUE_HERE
MESSAGE_PREFIX = PUT_VALUE_HERE

[GUI]
TITLE = PUT_VALUE_HERE
```
