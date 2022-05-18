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

starting grab_http.sh at Sel 17 Mei 2022 11:20:34  WIB
PREPARING TASKs: check grab_http.sh is execute by non-root privileges           isOK
PREPARING TASKs: check availability remote-host: rpz.warnet-ersa.net            isOK
PREPARING TASKs: check remote-host: rpz.warnet-ersa.net for passwordless ssh    isOK
PREPARING TASKs: check required packages on remote-host: rpz.warnet-ersa.net    isOK
PREPARING TASKs: check required packages on local-host: Q4OS                    isOK
PREPARING TASKs: check property of script-pack on local-host:Q4OS               isOK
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
    acquired: 717.836 entries.

processing ADULT CATEGORY with (3) additional remote-files
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.847.320 entries.

processing REDIRECTOR CATEGORY with (2) additional remote-files
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.739 entries.

processing PUBLICITE CATEGORY with (5) additional remote-files
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 48.841 entries.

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
    acquired: 765.140 entries.

processing IPV4 CATEGORY with (2) additional remote-files
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 164.485 entries.

acquired domains (6 CATEGORIES) in summary:
       adult: 4.847.320 entries
        ipv4:   164.485 entries
     malware:   765.140 entries
   publicite:    48.841 entries
  redirector:   108.739 entries
      trust+:   717.836 entries
       TOTAL: 6.652.361 entries

PRUNING: sub-domains if parent-domains present and sub-nets into CIDR blocks if any
       adult: 4.820.086 entries
        ipv4:   133.005 entries
     malware:   523.378 entries
   publicite:    48.451 entries
  redirector:   108.738 entries
      trust+:   656.174 entries
       TOTAL: 6.289.832 entries

[INFO] completed IN 2m:22s
WARNING: there are still remaining duplicate entries between CATEGORIES.
         consider continue to next TASKs.

CHOOSE one of the following options :
   1. eliminating duplicate entries between CATEGORY
   2. option [1] and rewriting all CATEGORIES to RPZ format [db.* files]
   3. options [1,2] and incrementing serial at zone-files [rpz.*]
   4. options [1,2,3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      also,'rndc reload' will be executed too
   *. quit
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
starting grab_dedup.sh at Sel 17 Mei 2022 11:24:56  WIB
[INFO] eliminating duplicate entries between CATEGORY
[INFO] FOUND 6 CATEGORIES: adult ipv4 malware publicite redirector trust+
eliminating duplicate entries based on ADULT
   STEP 1.2 = deduplicating malware entries             DONE
   STEP 1.3 = deduplicating publicite entries           DONE
   STEP 1.4 = deduplicating redirector entries          DONE
   STEP 1.5 = deduplicating trust+ entries              DONE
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
       adult: 4.820.086 entries
        ipv4:   133.005 entries
     malware:   490.232 entries
   publicite:    37.915 entries
  redirector:   107.195 entries
      trust+:   631.747 entries
       TOTAL: 6.220.180 entries
[INFO] completed IN 0m:9s


[2'th] TASKs:
starting grab_build.sh at Sel 17 Mei 2022 11:25:05  WIB
[INFO] splitting txt.adult to 750.000 lines/sub-category :
txt.adultaa txt.adultab txt.adultac txt.adultad txt.adultae txt.adultaf txt.adultag
[INFO] rewriting all CATEGORIES to RPZ format :
    rewriting txt.adultaa to db.adultaa       :  1.500.002 entries
    rewriting txt.adultab to db.adultab       :  1.500.002 entries
    rewriting txt.adultac to db.adultac       :  1.500.002 entries
    rewriting txt.adultad to db.adultad       :  1.500.002 entries
    rewriting txt.adultae to db.adultae       :  1.500.002 entries
    rewriting txt.adultaf to db.adultaf       :  1.500.002 entries
    rewriting txt.adultag to db.adultag       :    640.174 entries
    rewriting txt.ipv4 to db.ipv4             :    133.007 entries
    rewriting txt.malware to db.malware       :    980.466 entries
    rewriting txt.publicite to db.publicite   :     75.832 entries
    rewriting txt.redirector to db.redirector :    214.392 entries
    rewriting txt.trust+ to db.trust+         :  1.263.496 entries
                                        TOTAL : 12.307.379 entries
[INFO] completed IN 0m:8s


[3'th] TASKs:
starting grab_cereal.sh at Sel 17 Mei 2022 11:25:13  WIB
[INFO] incrementing serial of zone-files (rpz.* files)
[INFO] FOUND:   12 zone-files (complete)
[INFO] all serial zones incremented to 2022051734
[INFO] completed IN 235ms


[4'th] TASKs:
starting grab_scp.sh at Sel 17 Mei 2022 11:25:14  WIB
[INFO] archiving current RPZ-dBase, save in rpz.warnet-ersa.net:/home/rpz-2022-05-17.tar.gz
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz/
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 23:30:26
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[INFO] completed IN 0m:12s


TASKs based on 4'th options: DONE
bye!
```
