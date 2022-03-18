## Pointers
    ~$ grep -n "ssh -q" grab_lib
	 140:    ssh -q root@"$1" "cd /etc/bind && tar -czf $dbDump zones-rpz"
	 142:    ssh -q root@"$1" "find '$backupdir' -regextype posix-extended -regex '^.*(tar.gz)$' -mmin +1430 -print0 | xargs -0 -r rm"

## Create SSH Key
    Execute ssh-keygen [1]
    Hit enter at every questions
    It's create two files, id_rsa and id_rsa.pub in dir ~/.ssh/
    Copy id_rsa.pub to your bind9-server
## Export SSH Key
    ~$ ssh-copy-id -i ~/.ssh/id_rsa.pub root@your.bind9-server.example
