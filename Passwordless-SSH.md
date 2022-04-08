## Pointers
    ~$ grep -n "\(ssh\|rsync\)" grab_lib.sh 
    80:   printf "%31s latest [rpz.* and db.*] files to %s\n" "~[rsync]ronizing" "$1"
    111:f_scp() {   # passwordless ssh to BIND9-server for "backUP and sending the newDB"
    121:         ssh -q root@"$1" "cd /etc/bind; tar -I 'gzip -1' -cf $_ID zones-rpz"
    123:         ssh -q root@"$1" "find /home -regextype posix-extended -regex '^.*(tar.gz)$' -mmin +1430 -print0 | xargs -0 -r rm"
    126:         rsync -rqc zones-rpz/ root@"$1":/etc/bind/zones-rpz/
    130:         ssh root@"$1" "shutdown -r 5 --no-wall >> /dev/null 2>&1"
    133:         #ssh root@"$1" "rndc reload"
## Create SSH Key
    Execute ssh-keygen [1]
    Hit enter at every questions
    It's create two files, id_rsa and id_rsa.pub in dir ~/.ssh/
    Copy id_rsa.pub to your bind9-server
## Export SSH Key
    ~$ ssh-copy-id -i ~/.ssh/id_rsa.pub root@your.bind9-server.example
