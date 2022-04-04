### Change to Your BIND9-server FQDN or IP-address
```
    ~$ grep -n "rpz.warnet-ersa.net" *.sh
    grab_cereal.sh:38:   HOST="rpz.warnet-ersa.net"   # fqdn or ip-address
    grab_http.sh:182:HOST="rpz.warnet-ersa.net"      # fqdn or ip-address
    grab_scp.sh:17:HOST="rpz.warnet-ersa.net"   # fqdn or ip-address

    # use FQDN
    ~$ sed -i.bak "s/rpz.warnet-ersa.net/your.bind9-server.example/" *.sh

    # OR use IP-address
    ~$ sed -i.bak "s/rpz.warnet-ersa.net/IP-address of your bind9-server/" *.sh
```
### Change Your BIND9-server directory structure
For initial set-up, make a copy `db.* and rpz.*` from extracted [tar-ball file](https://github.com/ngadmini/Grabbing-Blacklist-for-Bind9-RPZ/releases/download/v2.2/gb4rpz-V2.2.tar.gz) to BIND9-server
```
    # on your linux desktop
    ~$ grep -n "INCLUDE" rpz.adultaa
    rpz.adultaa:15:$INCLUDE "/etc/bind/zones-rpz/db.adultaa"

    # jump to BIND9-server
    ~$ mkdir /etc/bind/zones-rpz

    # jump to your linux desktop
    ~$ scp gb4rpz-V2.2/{db,rpz}.* root@your.bind9-server.example:/etc/bind/zones-rpz

    # jump to BIND9-server
    ~$ ln -s /etc/bind/zones-rpz/rpz.* /etc/bind/
```
### Change to Your Current Local Time
There is the Indonesia Western Standard Time (WIB), Indonesia Central Standard Time (WITA), and Indonesia Eastern Standard Time (WIT). So, change according to your local time
```
    ngadimin@q4os:~/Documents/rpz_workdir$ grep -n WIB *.sh
    grab_lib.sh:132:         printf "HOST : \x1b[92m%s\x1b[0m scheduled for reboot at %s WIB\n" "$1" "$(faketime -f '+5m' date +%H:%M:%S)"

    # example if your Current Local Time is Indonesia Central Standard Time (WITA)
    ngadimin@q4os:~/Documents/rpz_workdir$ sed -i.bak 's/WIB/WITA/g' grab_lib.sh
```

### Change Your BIND9 Configuration Files
Depending on your preference, usually adjustments are made to the **named.cond and named.conf.local** associated with **Response Policy Zone**. Below is mine :
#### named.conf
```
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
```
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
```
# file name = named.conf.trusted-zones
#
zone "adultaa.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultaa";};
zone "adultab.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultab";};
zone "adultac.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultac";};
zone "adultad.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultad";};
zone "adultae.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultae";};
zone "adultaf.domain" {type master;check-names ignore;file "/etc/bind/rpz.adultaf";};
zone "doh.domain" {type master;check-names ignore;file "/etc/bind/rpz.doh";};
zone "ipv4.domain" {type master;check-names ignore;file "/etc/bind/rpz.ipv4";};
zone "malware.domain" {type master;check-names ignore;file "/etc/bind/rpz.malware";};
zone "publicite.domain" {type master;check-names ignore;file "/etc/bind/rpz.publicite";};
zone "redirector.domain" {type master;check-names ignore;file "/etc/bind/rpz.redirector";};
zone "safe.domain" {type master;check-names ignore;file "/etc/bind/rpz.safe";};
zone "trust+.domain" {type master;check-names ignore;file "/etc/bind/rpz.trust+";};
zone "warnet-ersa.net" {type master;file "/etc/bind/rpz.warsa";};
```
