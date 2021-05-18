## Documentation

**Required dependencies :**
- discord.js
- ytdl-core
- dotenv
- ffmpeg-static
- opusscript
- request (deprecated)

**Non-required dependencies :**
- nodemon

**Archived dependencies :**
- youtube-search

***

### index.js
- Main file
- Uses environment variables to classify sensitive variables

***

### commands.js
**Description**
- Checks each message for commands being used

**_Parameters_**

- **Discord** : 
    Discord.js import

- **client** : 
    client object, the bot

- **connectedGuilds** : 
    settings for each guild including prefix

- **callback** : 
    callback function

***
### error.js
**Description**
- Initializes an embed : used for displaying errors to users

**_Parameters_**

- **Discord** : 
    Discord.js import

- **client** : 
    client object, the bot

- **_** : 
    empty, not used

- **callback** : 
    callback function

***
### CMembed.js

**Description**
- Initializes an embed

**_Parameters_**

- **Discord** : 
    Discord.js import

- **client** : 
    client object, the bot

- **callback** : 
    callback function

***
### checkCommand.js

**Description**
- Checks if a command was used based on a selection of input

**_Parameters_**

- **prefix** : 
    Prefix for the guild

- **input** : 
    The selection of input to be checked against all commands and aliases

- **callback** : 
    callback function

***
### asyncObj.js - deprecated (removed in future version)

**Description**
- Provides a callback function for asynchronous logic

**_Parameters_**

- `n/a`

***
### aliases.js

**Description**
- Checks command against aliases : used in commands.js

**_Parameters_**

- **prefix** : 
    Prefix for the guild

- **input** : 
    The selection of input to be checked against all commands and aliases

- **command** : 
    Command to check input against

- **callback** : 
    callback function

***

### checkCommand.js

**Description**
- Checks inputs against all aliases and returns whether the input string is a command.

**_Parameters_**

- **prefix** : 
    Prefix for the guild

- **input** : 
    The selection of input to be checked against all aliases

- **callback** : 
    callback function

***

### a.js

**Description**
- Holds a list of all aliases

**_Parameters_**
`n/a`

***

### c.js

**Description**
- Holds a list of all commands with correct syntax

**_Parameters_**
`n/a`