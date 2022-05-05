<h1 align="center">wellcom to unofficial wiki</h1>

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

Starting grab_http.sh ... DATE: 2022-04-26 TIME: 00:50:03
PREPARING TASKs: Check grab_http.sh is execute by non-root privileges           isOK
PREPARING TASKs: Check availability bind9-server: 'rpz.warnet-ersa.net'         isOK
PREPARING TASKs: Check bind9-server: rpz.warnet-ersa.net for passwordless ssh   isOK
PREPARING TASKs: Check required packages on bind9-server: rpz.warnet-ersa.net   isOK
PREPARING TASKs: Check required packages on local host                          isOK
PREPARING TASKs: Check availability and property of script-pack                 isOK
PREPARING TASKs: Check the remote files isUP or isDOWN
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
All URLS of remote files isUP.

PERFORMING TASKs: Initiating CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

Processing TRUST+ CATEGORY with (3) additional remote file(s)
      grab_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
     grab_21: raw.githubusercontent.com/..?../domains.original                  DONE
       throw: porn domains into ADULT CATEGORY                                  DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 711.524 entries.

Processing ADULT CATEGORY with (3) additional remote file(s)
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.778.199 entries.

Processing REDIRECTOR CATEGORY with (2) additional remote file(s)
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.744 entries.

Processing PUBLICITE CATEGORY with (5) additional remote file(s)
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 49.868 entries.

Processing MALWARE CATEGORY with (8) additional remote file(s)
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
    acquired: 824.565 entries.

Processing IPV4 CATEGORY with (2) additional remote file(s)
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 164.861 entries.

Acquired domains (6 CATEGORIES) in summary:
       adult: 4.778.199 entries
        ipv4:   164.861 entries
     malware:   824.565 entries
   publicite:    49.868 entries
  redirector:   108.744 entries
      trust+:   711.524 entries
       TOTAL: 6.637.761 entries

PRUNING: sub-domains if parent-domains present and sub-nets into CIDR blocks if any
       adult: 4.751.766 entries
        ipv4:   133.385 entries
     malware:   523.363 entries
   publicite:    49.479 entries
  redirector:   108.743 entries
      trust+:   649.610 entries
       TOTAL: 6.216.346 entries

[INFO] Completed IN 2:18s
WARNING: there are still remaining duplicate entries between domain lists.
         consider continue to next TASKs.

CHOOSE one of the following options :
   1. eliminating duplicate entries between domain lists
   2. option [1] and rewriting all domain lists to RPZ format [db.* files]
   3. options [1,2] and incrementing serial at zone files [rpz.*]
   4. options [1,2,3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
   *. other than above to QUIT
ENTER: [1|2|3|4|*]              4

[4'th] TASK options chosen
CONTINUED to : ~eliminating duplicate entries between domain lists
               ~rewriting all domain lists to RPZ format [db.* files]
               ~incrementing serial zone files [rpz.*]
               ~syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at HOST: rpz.warnet-ersa.net to abort
Performing task based on 4'th options ...

[1'st] TASKs:
Starting grab_dedup.sh ... DATE: 2022-04-26 TIME: 00:52:30
[INFO] Eliminating duplicate entries between domain lists
[INFO] FOUND 6 domain lists: adult ipv4 malware publicite redirector trust+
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

deduplicating domain lists (6 CATEGORIES) in summary:
       adult: 4.751.766 entries
        ipv4:   133.385 entries
     malware:   490.197 entries
   publicite:    38.756 entries
  redirector:   107.200 entries
      trust+:   624.549 entries
       TOTAL: 6.145.853 entries
[INFO] Completed IN 0:8s


[2'nd] TASKs:
Starting grab_build.sh ... DATE: 2022-04-26 TIME: 00:52:38
[INFO] Splitting adult category to 750.000 lines/sub-category
[INFO] Rewriting all domain lists to RPZ format :
adultaa adultab adultac adultad adultae adultaf adultag ipv4 malware publicite redirector trust+
    rewriting ADULTAA to db.adultaa       :  1.500.002 entries
    rewriting ADULTAB to db.adultab       :  1.500.002 entries
    rewriting ADULTAC to db.adultac       :  1.500.002 entries
    rewriting ADULTAD to db.adultad       :  1.500.002 entries
    rewriting ADULTAE to db.adultae       :  1.500.002 entries
    rewriting ADULTAF to db.adultaf       :  1.500.002 entries
    rewriting ADULTAG to db.adultag       :    503.534 entries
    rewriting IPV4 to db.ipv4             :    133.387 entries
    rewriting MALWARE to db.malware       :    980.396 entries
    rewriting PUBLICITE to db.publicite   :     77.514 entries
    rewriting REDIRECTOR to db.redirector :    214.402 entries
    rewriting TRUST+ to db.trust+         :  1.249.100 entries
                                    TOTAL : 12.158.345 entries
[INFO] Completed IN 0:8s


[3'th] TASKs:
Starting grab_cereal.sh ... DATE: 2022-04-26% TIME: 00:52:46
[INFO] Incrementing serial of zone files (rpz.* files)
[INFO] FOUND:   12 complete
[INFO] ALL serial zones incremented to 2022042602
[INFO] Completed IN 0:0s


[4'th] TASKs:
Starting grab_scp.sh ... DATE: 2022-04-26 TIME: 00:52:46
[INFO] archiving oldDB, save in root@rpz.warnet-ersa.net:/home/rpz-2022-04-26.tar.gz
[INFO] find and remove old RPZ dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz/
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 00:57:57
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[INFO] Completed IN 0:11s


TASKs based on 4'th options: DONE
bye!
```
