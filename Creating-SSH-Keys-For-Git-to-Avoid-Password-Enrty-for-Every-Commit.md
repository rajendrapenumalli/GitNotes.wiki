**raj:~$ cd <enter>**
**raj:~$ pwd**
/home/raj

**raj@:~$ cd .ssh**

### raj@:~/.ssh$ ssh-keygen -t rsa -b 4096 -C "raj@gmail.com"
	Generating public/private rsa key pair.
	Enter file in which to save the key (/home/raj/.ssh/id_rsa): publicgxyzkey                                                                
	Enter passphrase (empty for no passphrase): 
	Enter same passphrase again: 
	Your identification has been saved in publicgxyzkey
	Your public key has been saved in publicgxyzkey.pub.
	The key fingerprint is:
	SHA256:0e1Fhqe5RMLnU7o8JiuHkvyMpc4aSqLCTqnEvzOzIF3 raj@gmail.com
	The key's randomart image is:
	+---[RSA 4096]----+
	|       .   .o    |
	|        o.+oo.   |
	|Bo+*o+o          |
	|=o +OoO          |
	+----[SHA256]-----+

### raj@:~/.ssh$ ll
	total 48
	drwx------  2 raj raj  4096 Feb 12 15:07 ./
	drwxrwxrwx 76 raj raj 12288 Feb 12 14:55 ../
	-rw-r--r--  1 raj raj 14174 Feb 10 13:40 known_hosts
	-rw-------  1 raj raj  3326 Feb 12 15:07 publicgxyzkey
	-rw-r--r--  1 raj raj   754 Feb 12 15:07 publicgxyzkey.pub

### raj@:~/.ssh$ eval "$(ssh-agent -s)"
	Agent pid 32311

### raj@:~/.ssh$ ssh-add ~/.ssh/publicgxyzkey
	Enter passphrase for /home/raj/.ssh/publicgxyzkey: 
	Identity added: /home/raj/.ssh/publicgxyzkey (/home/raj/.ssh/publicgxyzkey)

### raj@:~/.ssh$ ll
	total 48
	drwx------  2 raj raj 12288 Feb 12 14:55 ../
	-rw-r--r--  1 raj raj 14174 Feb 10 13:40 known_hosts
	-rw-------  1 raj raj  3326 Feb 12 15:07 publicgxyzkey
	-rw-r--r--  1 raj raj   754 Feb 12 15:07 publicgxyzkey.pub

### raj@:~/.ssh$ vi publicgxyzkey.pub

Copy Paste this in 
	Github Account settings >> Personal settings >> SSH and GPG keys
        ![Addnewsshkey.png](https://github.com/rajendrapenumalli/GitNotes/blob/master/Addnewsshkey.png)

### References:
1 Configuring multiple git account ssh keys :https://gist.github.com/jexchan/2351996

