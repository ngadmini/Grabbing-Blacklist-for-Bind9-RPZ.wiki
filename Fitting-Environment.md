### At your linux desktop workstation, check require package
```shell
     #package required
     ~$ sudo apt policy curl dos2unix faketime rsync libnet-netmask-perl

     #IF not, install with
     ~$ sudo apt install -y curl dos2unix faketime rsync libnet-netmask-perl
```
### Modify grab_cnf to Your BIND9-server environment
below, some variables you have to change. do not leave one of the following variables undefined. it's will be terminating script with error
```shell
      HOST=rpz.warnet-ersa.net   # specify in fqdn or ip-address
      RNDC_RELOAD=yes            # reload Remote Name Daemon Control (rndc)
                                 # set 'yes' to run <rndc reload>  or 'no' to <reboot>
      LC_NUMERIC=id_ID.UTF-8     # set to your locale country numeric
      RPZ_DOM="CNAME ."          # QNAME Trigger with NXDOMAIN Action for domains
      RPZ_IPV="rpz-nsip CNAME ." # NS-IP Trigger with NXDOMAIN Action for ip-address
                                 # change Resource Record <CNAME> and Right Hand Value <.>
                                 # if you have other policy RR and RH Value.
                                 # for example, change Right Hand Value with <block.example.net.>:
                                 #   RPZ_DOM="CNAME block.example.net."
                                 #   or
                                 #   RPZ_DOM="IN CNAME block.example.net."
                                 #   RPZ_IPV="rpz-nsip CNAME block.example.net."
                                 # for more detail about rpz policy action, please see:
                                 #   <https://www.zytrax.com/books/dns/ch7/rpz.html#policy-actions>
                                 # this below value <RR_RH="CNAME ."> are define for:
      ZONE_DIR=/etc/bind/zones-rpz
                                 # change to directory where zone-files (rpz.* and db.*) are located
```
### Check rsync and pigz installed at your BIND9-server
```shell
     #package required
     ~$ apt policy pigz rsync

     #IF not, install with
     ~$ apt install -y pigz rsync
```
### Change Your BIND9-server directory structure
For initial set-up, make a copy `db.* and rpz.*` from extracted [tar-ball file (gb4rpz-v6.5.tar.gz)](https://github.com/ngadmini/Grabbing-Blacklist-for-Bind9-RPZ/releases/download/v6.5/gb4rpz-v6.5.tar.gz) to BIND9-server.
```shell
    # on your linux desktop
    ~$ grep -n "INCLUDE" v6.5/rpz.*
    v6.5/rpz.adultaa:20:$INCLUDE "/etc/bind/zones-rpz/db.adultaa"
    ... sliced ...

    ~$ ssh root@your.bind9-server.example "mkdir /etc/bind/zones-rpz"
    ~$ scp v6.5/{db,rpz}.* root@your.bind9-server.example:/etc/bind/zones-rpz
    ~$ ssh root@your.bind9-server.example "ln -s /etc/bind/zones-rpz/rpz.* /etc/bind/"
```
### Change Your BIND9 Configuration Files
Depending on your preference, usually adjustments are made to the **named.conf and named.conf.local** associated with **Response Policy Zone**. Below is mine :
#### named.conf
```shell
# This is the primary configuration file for the BIND DNS server named.
#
# Please read /usr/share/doc/bind9/README.Debian.gz for information on the 
# structure of BIND configuration files in Debian, *BEFORE* you customize 
# this configuration file.
# If you are just adding zones, please do that in /etc/bind/named.conf.local

# https://www.countryipblocks.net/bogons/cidr_ipv4_bogons.txt
# https://www.team-cymru.org/Services/Bogons/bogon-bn-agg.txt
acl "bogon" { 0/8; 100.64/10; 169.254/16; 192/24; 192.0.2/24; 198.18/15; 198.51.100/24; 203.0.113/24; 224/3; 240/4;};
acl "inter" { localhost; 192.168/16; 172.16/12; 10/8; };
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.logs";
include "/etc/bind/rndc.key";
controls { inet 127.0.0.1 port 953 allow { 127.0.0.1; } keys { rndc-key; }; };
server ::/0 { bogus yes; };
```
#### named.conf.local
```shell
# Do any local configuration here
# Consider adding the 1918 zones here, if they are not used in your organization

view "trusted" {
   match-clients {inter;};
   recursion yes;
   allow-query {inter;};
   allow-query-cache {inter;};
   allow-recursion {inter;};
   allow-transfer {none;};
   response-policy {	# split in separated zone files
      zone "adultaa.domain";
      zone "adultab.domain";
      zone "adultac.domain";
      zone "adultad.domain";
      zone "adultae.domain";
      zone "adultaf.domain";
      zone "adultag.domain";
      zone "doh.domain";
      zone "ipv4.domain";
      zone "malware.domain";
      zone "publicite.domain";
      zone "redirector.domain";
      zone "safe.domain";
      zone "trust+.domain";
      } break-dnssec yes qname-wait-recurse no nsip-wait-recurse no max-policy-ttl 604800;
   include "/etc/bind/zones.rfc1918";	# we don't use reverse-zone
   include "/etc/bind/named.conf.default-zones";
   include "/etc/bind/named.conf.trusted-zones";
   };

view "untrusted" chaos {
   match-clients {any;};
   recursion no;
   zone "." {type hint;file "/dev/null";};
   zone "bind" {type master;file "/etc/bind/rpz.chaos";allow-query {inter;};allow-transfer {none;};};
   };
```
#### named.conf.trusted-zones
```shell
# file name = named.conf.trusted-zones
#    pay attention to path of rpz.* files. it's a sym-link reffer to /etc/bind9/zones-{rpz,conf}/rpz.*
#    create sym-link first and check it's with 'ls -lah | grep rpz'
#
zone "adultaa.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultaa";};
zone "adultab.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultab";};
zone "adultac.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultac";};
zone "adultad.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultad";};
zone "adultae.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultae";};
zone "adultaf.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultaf";};
zone "adultag.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultag";};
zone "doh.domain" {type master;check-names ignore;file "/etc/bind/rpz.doh";};
zone "ipv4.domain" {type master;check-names ignore;file "/etc/bind/rpz.ipv4";};
zone "malware.domain" {type master;check-names ignore;file "/etc/bind/rpz.malware";};
zone "publicite.domain" {type master;check-names ignore;file "/etc/bind/rpz.publicite";};
zone "redirector.domain" {type master;check-names ignore;file "/etc/bind/rpz.redirector";};
zone "safe.domain" {type master;check-names ignore;file "/etc/bind/rpz.safe";};
zone "trust+.domain" {type master;check-names ignore;file "/etc/bind/rpz.trust+";};
zone "warnet-ersa.net" {type master;file "/etc/bind/rpz.warsa";};
```
