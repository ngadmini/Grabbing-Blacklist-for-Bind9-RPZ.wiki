## Pointers
    ~$ grep -n "\(ssh\|rsync\)" grab_lib.sh 
    117:f_scp() {   # passwordless ssh to BIND9-server for "backUP and sending the newDB"
    127:         ssh -q root@"$1" "cd /etc/bind; tar -I 'gzip -1' -cf $dbID zones-rpz"
    129:         ssh -q root@"$1" "find /home -regextype posix-extended -regex '^.*(tar.gz)$' -mmin +1430 -print0 | xargs -0 -r rm"
    132:         rsync -rqc zones-rpz/ root@"$1":/etc/bind/zones-rpz/
    135:         ssh root@"$1" "shutdown -r 5 --no-wall >> /dev/null 2>&1"
    138:         #ssh root@"$1" "rndc reload"
## Create SSH Key
    Execute ssh-keygen [1]
    Hit enter at every questions
    It's create two files, id_rsa and id_rsa.pub in dir ~/.ssh/
    Copy id_rsa.pub to your bind9-server
## Export SSH Key
    ~$ ssh-copy-id -i ~/.ssh/id_rsa.pub root@your.bind9-server.example
