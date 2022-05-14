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

starting grab_http.sh ... DATE: 2022-05-14 TIME: 13:30:59
PREPARING TASKs: check grab_http.sh is execute by non-root privileges           isOK
PREPARING TASKs: check availability bind9-server: 'rpz.warnet-ersa.net'         isOK
PREPARING TASKs: check bind9-server: rpz.warnet-ersa.net for passwordless ssh   isOK
PREPARING TASKs: check required packages on bind9-server: rpz.warnet-ersa.net   isOK
PREPARING TASKs: check required packages on local host                          isOK
PREPARING TASKs: check availability and property of script-pack                 isOK
PREPARING TASKs: check the remote files isUP or isDOWN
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

PERFORMING TASKs: initiating CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

processing TRUST+ CATEGORY with (3) additional remote file(s)
      grab_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
     grab_21: raw.githubusercontent.com/..?../domains.original                  DONE
       throw: porn domains into ADULT CATEGORY                                  DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 714.833 entries.

processing ADULT CATEGORY with (3) additional remote file(s)
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.829.880 entries.

processing REDIRECTOR CATEGORY with (2) additional remote file(s)
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.747 entries.

processing PUBLICITE CATEGORY with (5) additional remote file(s)
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 48.933 entries.

processing MALWARE CATEGORY with (8) additional remote file(s)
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
    acquired: 769.445 entries.

processing IPV4 CATEGORY with (2) additional remote file(s)
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 164.057 entries.

acquired domains (6 CATEGORIES) in summary:
       adult: 4.829.880 entries
        ipv4:   164.057 entries
     malware:   769.445 entries
   publicite:    48.933 entries
  redirector:   108.747 entries
      trust+:   714.833 entries
       TOTAL: 6.635.895 entries

PRUNING: sub-domains if parent-domains present and sub-nets into CIDR blocks if any
       adult: 4.802.728 entries
        ipv4:   132.575 entries
     malware:   530.439 entries
   publicite:    48.543 entries
  redirector:   108.746 entries
      trust+:   653.305 entries
       TOTAL: 6.276.336 entries

[INFO] completed IN 2:15s
WARNING: there are still remaining duplicate entries between domain lists.
         consider continue to next TASKs.

CHOOSE one of the following options :
   1. eliminating duplicate entries between domain lists
   2. option [1] and rewriting all domain lists to RPZ format [db.* files]
   3. options [1,2] and incrementing serial at zone files [rpz.*]
   4. options [1,2,3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
   *. quit
ENTER: [1|2|3|4|*]              4

[4'th] TASK options choosen
CONTINUED to : ~eliminating duplicate entries between domain lists
               ~rewriting all domain lists to RPZ format [db.* files]
               ~incrementing serial zone files [rpz.*]
               ~syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at HOST: rpz.warnet-ersa.net to abort
Performing tasks based on 4'th options ...

[1'st] TASKs:
starting grab_dedup.sh ... DATE: 2022-05-14 TIME: 13:34:03
[INFO] eliminating duplicate entries between domain lists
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

[INFO] deduplicating domains (6 CATEGORIES) in summary:
       adult: 4.802.728 entries
        ipv4:   132.575 entries
     malware:   497.294 entries
   publicite:    38.000 entries
  redirector:   107.203 entries
      trust+:   628.913 entries
       TOTAL: 6.206.713 entries
[INFO] completed IN 0:8s


[2'th] TASKs:
starting grab_build.sh ... DATE: 2022-05-14 TIME: 13:34:11
[INFO] splitting adult category to 750.000 lines/sub-category
[INFO] rewriting all domain lists to RPZ format :
adultaa adultab adultac adultad adultae adultaf adultag ipv4 malware publicite redirector trust+
    rewriting ADULTAA to db.adultaa       :  1.500.002 entries
    rewriting ADULTAB to db.adultab       :  1.500.002 entries
    rewriting ADULTAC to db.adultac       :  1.500.002 entries
    rewriting ADULTAD to db.adultad       :  1.500.002 entries
    rewriting ADULTAE to db.adultae       :  1.500.002 entries
    rewriting ADULTAF to db.adultaf       :  1.500.002 entries
    rewriting ADULTAG to db.adultag       :    605.458 entries
    rewriting IPV4 to db.ipv4             :    132.577 entries
    rewriting MALWARE to db.malware       :    994.590 entries
    rewriting PUBLICITE to db.publicite   :     76.002 entries
    rewriting REDIRECTOR to db.redirector :    214.408 entries
    rewriting TRUST+ to db.trust+         :  1.257.828 entries
                                    TOTAL : 12.280.875 entries
[INFO] completed IN 0:9s


[3'th] TASKs:
starting grab_cereal.sh ... DATE: 2022-05-14 TIME: 13:34:20
[INFO] incrementing serial of zone files (rpz.* files)
[INFO] FOUND:   12 complete
[INFO] all serial zones incremented to 2022051414
[INFO] completed IN 0:0s


[4'th] TASKs:
starting grab_scp.sh ... DATE: 2022-05-14% TIME: 13:34:20
[INFO] archiving oldDB, save in root@rpz.warnet-ersa.net:/home/rpz-2022-05-14.tar.gz
[INFO] find and remove old RPZ dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz/
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 13:39:31
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort

[INFO] completed IN 0:11s


TASKs based on 4'th options: DONE
bye!
```
