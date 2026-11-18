# Level 0

### SSH into Bandit Bash

We are given:

**Host:** _bandit.labs.overthewire.org_

**Port:** _2220_

**Username:** _bandit0_

**Password:** _bandit0_

Full Command: `ssh -p 2220 bandit0@bandit.labs.overthewire.org`

# Level 1

### Find the _readme_ file

**Location:** _home directory_

**File Name:** _readme_

First Command: `find /home -type f -name 'readme'`

Second Command: `cat ./bandit0/readme`

**Open a document and paste the password into it!**

Exit current session

Final Command: `ssh -p 2220 bandit1@bandit.labs.overthewire.org`

# Level 2

### Find the **-** file

**Location:** _home directory_

**File Name:** **-**

First Command: `find ./ -type f -name '-'`

Second Command: `cat ./-`

Exit current session

Final Command: `ssh -p 2220 bandit2@bandit.labs.overthewire.org`

# Level 3

### Find the spaced file

**Location:** _home directory_

**File Name:** _--spaces in this filename--_

First Command: `find ./ -type f -name '--spaces in this filename--'`

Second Command: `cat ./'--spaces in this filename--'`