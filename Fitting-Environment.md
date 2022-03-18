### Change to Your BIND9-server FQDN or IP-address
	 ~$ grep -n "rpz.warnet-ersa.net" grab_{http,scp,cereal}.sh
	 grab_http.sh:180:host="rpz.warnet-ersa.net"		# tailorized to your environment
	 grab_scp.sh:16:host="rpz.warnet-ersa.net"		# tailorized to your environment
	 grab_cereal.sh:41:      host="rpz.warnet-ersa.net"

	 # us FQDN
    ~$ sed -i.bak "s/rpz.warnet-ersa.net/your.bind9-server.example/" *.sh

    # OR use IP-address
    ~$ sed -i.bak "s/rpz.warnet-ersa.net/10.11.12.13/" *.sh
<!--
### Change to Your back-up direcory, if you want
    ~$ grep -n "backupdir=" grab_lib.sh 
    123:    backupdir="/home"
    ~$ sed -i.bak "123s/^.*$/\/anywhere_you_want/" grab_lib.sh
-->
### Change Your BIND9-server directory structure
    ~$ grep -n "INCLUDE" rpz.adultaa
    rpz.adultaa:15:$INCLUDE "/etc/bind/zones-rpz/db.adultaa"
    ~$ mkdir /etc/bind/zones-rpz
