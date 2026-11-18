# Level 1

### SSH into Bandit Bash

We are given:

**Host:** _bandit.labs.overthewire.org_

**Port:** _2220_

**Username:** _bandit0_

**Password:** _bandit0_

Full Command: `ssh -p 2220 bandit0@bandit.labs.overthewire.org`

# Level 2

### Find the _readme_ file

**Start:** 'home'

First Command: `find /home -type f -name 'readme'`

Second Command: `cat ./bandit0/readme`

**Open a document and paste the password into it!**

Exit current session

Final Command: `ssh -p 2220 bandit1@bandit.labs.overthewire.org`