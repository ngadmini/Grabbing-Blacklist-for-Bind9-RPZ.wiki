<h1 align="center">wellcome to unofficial wiki</h1>

we use nano editor with the following profile in ~/.nanorc:
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ less ~/.nanorc
set casesensitive
set tabsize 3
set titlecolor red,yellow
```
## The Output Display
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ ./grab_http.sh 

starting grab_http.sh at Sel 24 Mei 2022 10:48:02  WIB
PREPARING TASKs: check grab_http.sh is execute by non-root privileges           isOK
PREPARING TASKs: check required packages on local-host: 172.30.255.249          isOK
PREPARING TASKs: check properties of script-pack on local-host: 172.30.255.249  isOK
PREPARING TASKs: check the remote-files isUP or isDOWN
      urls_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             isUP
      urls_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          isUP
      urls_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          isUP
      urls_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         isUP
      urls_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        isUP
      urls_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               isUP
      urls_6: blocklistproject.github.io/..?../porn-nl.txt                      isUP
      urls_7: raw.githubusercontent.com/..?../db_trustpositif.txt               isUP
      urls_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               isUP
      urls_9: v.firebog.net/..?../Easylist.txt                                  isUP
     urls_10: v.firebog.net/..?../AdguardDNS.txt                                isUP
     urls_11: s3.amazonaws.com/..?../simple_ad.txt                              isUP
     urls_12: raw.githubusercontent.com/..?../hostnames.txt                     isUP
     urls_13: urlhaus.abuse.ch/..?../rpz                                        isUP
     urls_14: v.firebog.net/..?../Prigent-Malware.txt                           isUP
     urls_15: blocklistproject.github.io/..?../phishing-nl.txt                  isUP
     urls_16: blocklistproject.github.io/..?../malware-nl.txt                   isUP
     urls_17: blocklistproject.github.io/..?../ransomware-nl.txt                isUP
     urls_18: raw.githubusercontent.com/..?../malware                           isUP
     urls_19: raw.githubusercontent.com/..?../firehol_level3.netset             isUP
     urls_20: raw.githubusercontent.com/..?../malware.ip                        isUP
     urls_21: raw.githubusercontent.com/..?../domains.original                  isUP
------------------------------
All URLS of remote-files isUP.

PERFORMING TASKs: initiating CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

processing TRUST+ CATEGORY with (3) additional remote-files
      grab_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
     grab_21: raw.githubusercontent.com/..?../domains.original                  DONE
       throw: porn domains into ADULT CATEGORY                                  DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 1.600.028 entries.

processing ADULT CATEGORY with (3) additional remote-files
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.935.795 entries.

processing REDIRECTOR CATEGORY with (2) additional remote-files
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.742 entries.

processing PUBLICITE CATEGORY with (5) additional remote-files
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 49.045 entries.

processing MALWARE CATEGORY with (8) additional remote-files
      grab_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
     grab_12: raw.githubusercontent.com/..?../hostnames.txt                     DONE
     grab_13: urlhaus.abuse.ch/..?../rpz                                        DONE
     grab_14: v.firebog.net/..?../Prigent-Malware.txt                           DONE
     grab_15: blocklistproject.github.io/..?../phishing-nl.txt                  DONE
     grab_16: blocklistproject.github.io/..?../malware-nl.txt                   DONE
     grab_17: blocklistproject.github.io/..?../ransomware-nl.txt                DONE
     grab_18: raw.githubusercontent.com/..?../malware                           DONE
      fixing: bads, duplicates and false entries at MALWARE                     DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 799.780 entries.

processing IPV4 CATEGORY with (2) additional remote-files
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 165.405 entries.

acquired domains (6 CATEGORIES) in summary:
       adult: 4.935.795 entries
        ipv4:   165.405 entries
     malware:   799.780 entries
   publicite:    49.045 entries
  redirector:   108.742 entries
      trust+: 1.600.028 entries
       TOTAL: 7.658.795 entries

PRUNING: sub-domains if parent-domains present and sub-nets into CIDR blocks if any
       adult: 4.893.499 entries
        ipv4:   133.942 entries
     malware:   523.603 entries
   publicite:    48.656 entries
  redirector:   108.741 entries
      trust+: 1.167.770 entries
       TOTAL: 6.876.211 entries

[INFO] completed IN 2m:31s
WARNING: there are still remaining duplicate entries between CATEGORIES.
         consider continue to next TASKs.

CHOOSE one of the following options :
   1) eliminating duplicate entries between CATEGORY
   2) option [1] and rewriting all CATEGORIES to RPZ format [db.* files]
   3) options [1,2] and incrementing serial at zone-files [rpz.*]
   4) options [1,2,3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at HOST: rpz.warnet-ersa.net to abort
   *) quit
ENTER: [1|2|3|4|*]              4

[4'th] TASK options chosen
CONTINUED to : ~eliminating duplicate entries between CATEGORY
               ~rewriting all CATEGORIES to RPZ format [db.* files]
               ~incrementing serial zone-files [rpz.*]
               ~syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at HOST: rpz.warnet-ersa.net to abort
Performing tasks based on 4'th options ...

[1'st] TASKs:
starting grab_dedup.sh at Sel 24 Mei 2022 10:51:10  WIB
[INFO] eliminating duplicate entries between CATEGORY
[INFO] FOUND 6 CATEGORIES: adult ipv4 malware publicite redirector trust+
eliminating duplicate entries based on ADULT
   STEP 0.2 = deduplicating malware entries             DONE
   STEP 0.3 = deduplicating publicite entries           DONE
   STEP 0.4 = deduplicating redirector entries          DONE
   STEP 0.5 = deduplicating trust+ entries              DONE
eliminating duplicate entries based on IPV4             do nothing
eliminating duplicate entries based on MALWARE
   STEP 2.3 = deduplicating publicite entries           DONE
   STEP 2.4 = deduplicating redirector entries          DONE
   STEP 2.5 = deduplicating trust+ entries              DONE
eliminating duplicate entries based on PUBLICITE
   STEP 3.4 = deduplicating redirector entries          DONE
   STEP 3.5 = deduplicating trust+ entries              DONE
eliminating duplicate entries based on REDIRECTOR
   STEP 4.5 = deduplicating trust+ entries              DONE
eliminating duplicate entries based on TRUST+           do nothing

[INFO] deduplicating domains (6 all CATEGORIES) in summary:
       adult: 4.893.499 entries
        ipv4:   133.942 entries
     malware:   478.401 entries
   publicite:    38.055 entries
  redirector:   107.191 entries
      trust+:   827.861 entries
       TOTAL: 6.478.949 entries
[INFO] completed IN 0m:12s


[2'nd] TASKs:
starting grab_build.sh at Sel 24 Mei 2022 10:51:22  WIB
[INFO] splitting txt.adult to 749.999 lines/sub-category :
txt.adultaa txt.adultab txt.adultac txt.adultad txt.adultae txt.adultaf txt.adultag
[INFO] splitting txt.trust+ to 499.999 lines/sub-category :
txt.trust+aa txt.trust+ab
[INFO] rewriting all CATEGORIES to RPZ format 
    rewriting txt.adultaa to db.adultaa       :  1.500.000 entries
    rewriting txt.adultab to db.adultab       :  1.500.000 entries
    rewriting txt.adultac to db.adultac       :  1.500.000 entries
    rewriting txt.adultad to db.adultad       :  1.500.000 entries
    rewriting txt.adultae to db.adultae       :  1.500.000 entries
    rewriting txt.adultaf to db.adultaf       :  1.500.000 entries
    rewriting txt.adultag to db.adultag       :    787.012 entries
    rewriting txt.ipv4 to db.ipv4             :    133.944 entries
    rewriting txt.malware to db.malware       :    956.804 entries
    rewriting txt.publicite to db.publicite   :     76.112 entries
    rewriting txt.redirector to db.redirector :    214.384 entries
    rewriting txt.trust+aa to db.trust+aa     :  1.000.000 entries
    rewriting txt.trust+ab to db.trust+ab     :    655.726 entries
                                        TOTAL : 12.823.982 entries
[INFO] completed IN 0m:8s


[3'th] TASKs:
starting grab_cereal.sh at Sel 24 Mei 2022 10:51:30  WIB
[INFO] incrementing serial of zone-files (rpz.* files)
[INFO] FOUND:   13 zone-files (complete)
[INFO] all serial zones incremented to 2022052417
[INFO] completed IN 182ms


[4'th] TASKs:
starting grab_scp.sh at Sel 24 Mei 2022 10:51:31  WIB
[INFO] check compatibility: rpz.warnet-ersa.net with passwordless ssh   isOK
[INFO] check availability: /var/bind9/chroot/etc/bind/zones-rpz in rpz.warnet-ersa.net  isOK
[INFO] check required packages in rpz.warnet-ersa.net   isOK
[INFO] archiving current RPZ-dBase, save in rpz.warnet-ersa.net:/home/rpz-2022-05-24.tar.gz
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/var/bind9/chroot/etc/bind/zones-rpz
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 22:56:31
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[INFO] completed IN 0m:11s


TASKs based on 4'th options: DONE
bye!
```
