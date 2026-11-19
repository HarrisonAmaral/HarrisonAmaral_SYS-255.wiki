# Level 0

### SSH into Bandit Bash

We are given:

**Host:** _bandit.labs.overthewire.org_

**Port:** _2220_

**Username:** _bandit0_

**Password:** _bandit0_

Full Command: `ssh -p 2220 bandit0@bandit.labs.overthewire.org`

# Level 0.5

### Find the _readme_ file

**Location:** _home directory_

**File Name:** _readme_

First Command: `find /home -type f -name 'readme'`

Second Command: `cat ./bandit0/readme`

**Open a document and paste the password into it!**

Exit current session

Final Command: `ssh -p 2220 bandit1@bandit.labs.overthewire.org`

# Level 1

### Find the **-** file

**Location:** _home directory_

**File Name:** **-**

First Command: `find ./ -type f -name '-'`

Second Command: `cat ./-`

Exit current session

Final Command: `ssh -p 2220 bandit2@bandit.labs.overthewire.org`

# Level 2

### Find the spaced file

**Location:** _home directory_

**File Name:** _--spaces in this filename--_

First Command: `find ./ -type f -name '--spaces in this filename--'`

Second Command: `cat ./'--spaces in this filename--'`

Exit current session

Final Command: `ssh -p 2220 bandit3@bandit.labs.overthewire.org`

# Level 3

### Find the hidden file

**Location:** _inhere directory_

First Command: `cd inhere`

Second Command: `ls -a`

Third Command: `cat ./'...Hiding-From-You'`

Exit current session

Final Command: `ssh -p 2220 bandit4@bandit.labs.overthewire.org`

# Level 4

### Locate the human-readable file

**Location:** _inhere directory_

**Target File:** _Human-readable_

First Command: `cd inhere`

Second Command: `file ./*`

Third Command: `cat ./'-file07'`

Exit current session

Final Command: `ssh -p 2220 bandit5@bandit.labs.overthewire.org`

# Level 5

### Search for a specific file

**Location:** _inhere directory_

**Requirements:** _human-readable, 1033 bytes in size, and not executable_

First Command: `cd inhere`

Second Command: `find ./ -type f -size 1033c ! -executable -exec file {} +`

Third Command: `cat ./maybehere07/'.file2'`

Exit current session

Final Command: `ssh -p 2220 bandit6@bandit.labs.overthewire.org`

# Level 6

### Search for specific file

**Location:** _server_

**Requirements:** _owned by user bandit7, owned by group bandit6, 33 bytes in size

First Command: `cd  /`

Second Command: `find -size 33c -user 'bandit7' -group 'bandit6' |& grep -v 'find'`

Third Command `cat ./var/lib/dpkg/info/bandit7.password`

Exit current session

Final Command: `ssh -p 2220 bandit7@bandit.labs.overthewire.org`

# Level 7

### Search for text

**Location:** _data.txt_

**Position:** _Beside "millionth"_

First command: `grep 'millionith' data.txt`

Exit current session

Final Command: `ssh -p 2220 bandit8@bandit.labs.overthewire.org`

# Level 8

### Search for the unique password

**Location:** _data.txt_

**Requirement:** _It's unique_

First Command: `grep -oE '\w+' data.txt | sort | uniq -u`

Exit current session

Final Command: `ssh -p 2220 bandit9@bandit.labs.overthewire.org`

# Level 9

### Find the string following several '=' signs

**Location:** _data.txt_

**Requirement:** _Preceded by several '=' signs_

First Command: `strings data.txt | grep '==='`

Exit current session

Final Command: `ssh -p 2220 bandit10@bandit.labs.overthewire.org`

# Level 10

### Decode base64

**Location:** _data.txt_

First Command: `base64 -d data.txt`

Exit current session

Final Command: `ssh -p 2220 bandit11@bandit.labs.overthewire.org`

# Level 11

### Decode a Caesar cypher

**Location:** _data.txt_

**Information:** _The password is shifted by 13 characters_

First Command: `strings data.txt | tr 'a-zA-Z' 'n-za-mN-ZA-M'`

Exit current session

Final Command: `ssh -p 2220 bandit12@bandit.labs.overthewire.org`

# Level 12

### Decode a hex dump

Commands:

* `mkdir /tmp/existin`

* `cp ./data.txt /tmp/existin`

* `cd /tmp/existin`

* `xxd -r data.txt > decode.txt`

* `file decode.txt`

* `mv decode.txt decode.(Zipped method extension)`

* `(Zip method) -d decode.(Zip extension)`

* Repeat

Exit current session

Final Command: `ssh -p 2220 bandit13@bandit.labs.overthewire.org`

# Level 13

### Copying a file via shell

**Have:** _User and private key_

**Location:** _/etc/bandit_pass/bandit14_

Exit current session

First Command: `scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private ./`

Second Command: `scp -i sshkey.private -P 2220 bandit14@bandit.labs.overthewire.org:/etc/bandit_pass/bandit14 ./`

Third Command: `type bandit14`

# Level 14

### Tell a port something

**Location:** _localhost_

**Port:** _30000_

**Message:** _Most recent password_

First Command: `ssh -p 2220 bandit13@bandit.labs.overthewire.org`

Second Command: `echo '(recent password)' | nc localhost 30000`

Exit current session

Final Command: `ssh -p 2220 bandit15@bandit.labs.overthewire.org`

# Level 15

### Send most recent password via SSL

**Location:** _localhost_

**Port:** _30001_

**Message:** _Most recent password_

**Method:** _openssl_

First Command: `echo '(recent password)' | openssl s_client -connect localhost:30001 -quiet`

Exit current session

Final Command: `ssh -p 2220 bandit16@bandit.labs.overthewire.org`

# Level 16

### Locate server by service

First Command: `nmap -sV -p 31000-32000 localhost`

Second Command: `echo '(recent password)' | openssl s_client -connect localhost:31790 -quiet`

Exit current session

Final Command: `ssh -p 2220 -i (New file containing private key) bandit17@bandit.labs.overthewire.org`

# Level 17

### Finding differences between files

First Command: `diff passwords.old passwords.new`

Exit current session

Final Command: `ssh -p 2220 bandit18@bandit.labs.overthewire.org`

**You should get kicked out with the "Byebye !" response!**

# Level 18

### Get past an auto log out script

First Command: `ssh -p 2220 bandit18@bandit.labs.overthewire.org "cat readme"`

Final Command: `ssh -p 2220 bandit19@bandit.labs.overthewire.org`

# Level 19

### Utilize scripts

First Command: `./bandit20-do`

Second Command: `./bandit20-do cat /etc/bandit_pass/bandit20`

Exit current session

Final Command: `ssh -p 2220 bandit20@bandit.labs.overthewire.org`

# Level 20

### Setup and listen onto a port

First Command: `cat /etc/bandit_pass/bandit20 | nc -l -p 15513 &`

Final Command: `./suconnect 15513`