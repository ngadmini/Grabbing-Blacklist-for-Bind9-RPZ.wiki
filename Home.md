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

starting grab_http.sh ... DATE: 2022-05-16 TIME: 04:15:30
PREPARING TASKs: check grab_http.sh is execute by non-root privileges           isOK
PREPARING TASKs: check availability remote-host: rpz.warnet-ersa.net            isOK
PREPARING TASKs: check remote-host: rpz.warnet-ersa.net for passwordless ssh    isOK
PREPARING TASKs: check required packages on remote-host: rpz.warnet-ersa.net    isOK
PREPARING TASKs: check required packages on local-host                          isOK
PREPARING TASKs: check availability and property of script-pack on local-host   isOK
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
    acquired: 4.847.246 entries.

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
    acquired: 48.840 entries.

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
    acquired: 770.108 entries.

processing IPV4 CATEGORY with (2) additional remote-files
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 164.445 entries.

acquired domains (6 CATEGORIES) in summary:
       adult: 4.847.246 entries
        ipv4:   164.445 entries
     malware:   770.108 entries
   publicite:    48.840 entries
  redirector:   108.739 entries
      trust+:   717.836 entries
       TOTAL: 6.657.214 entries

PRUNING: sub-domains if parent-domains present and sub-nets into CIDR blocks if any
       adult: 4.820.013 entries
        ipv4:   132.964 entries
     malware:   531.101 entries
   publicite:    48.450 entries
  redirector:   108.738 entries
      trust+:   656.174 entries
       TOTAL: 6.297.440 entries

[INFO] completed IN 2:17s
WARNING: there are still remaining duplicate entries between domain lists.
         consider continue to next TASKs.

CHOOSE one of the following options :
   1. eliminating duplicate entries between domain lists
   2. option [1] and rewriting all domain lists to RPZ format [db.* files]
   3. options [1,2] and incrementing serial at zone-files [rpz.*]
   4. options [1,2,3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
   *. quit
ENTER: [1|2|3|4|*]              4

[4'th] TASK options choosen
CONTINUED to : ~eliminating duplicate entries between domain lists
               ~rewriting all domain lists to RPZ format [db.* files]
               ~incrementing serial zone-files [rpz.*]
               ~syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at HOST: rpz.warnet-ersa.net to abort
Performing tasks based on 4'th options ...

[1'st] TASKs:
starting grab_dedup.sh ... DATE: 2022-05-16 TIME: 04:19:23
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
       adult: 4.820.013 entries
        ipv4:   132.964 entries
     malware:   497.950 entries
   publicite:    37.906 entries
  redirector:   107.195 entries
      trust+:   631.753 entries
       TOTAL: 6.227.781 entries
[INFO] completed IN 0:8s


[2'th] TASKs:
starting grab_build.sh ... DATE: 2022-05-16 TIME: 04:19:31
[INFO] splitting adult category to 750.000 lines/sub-category
[INFO] rewriting all domain lists to RPZ format :
adultaa adultab adultac adultad adultae adultaf adultag ipv4 malware publicite redirector trust+
    rewriting ADULTAA to db.adultaa       :  1.500.002 entries
    rewriting ADULTAB to db.adultab       :  1.500.002 entries
    rewriting ADULTAC to db.adultac       :  1.500.002 entries
    rewriting ADULTAD to db.adultad       :  1.500.002 entries
    rewriting ADULTAE to db.adultae       :  1.500.002 entries
    rewriting ADULTAF to db.adultaf       :  1.500.002 entries
    rewriting ADULTAG to db.adultag       :    640.028 entries
    rewriting IPV4 to db.ipv4             :    132.966 entries
    rewriting MALWARE to db.malware       :    995.902 entries
    rewriting PUBLICITE to db.publicite   :     75.814 entries
    rewriting REDIRECTOR to db.redirector :    214.392 entries
    rewriting TRUST+ to db.trust+         :  1.263.508 entries
                                    TOTAL : 12.322.622 entries
[INFO] completed IN 0:9s


[3'th] TASKs:
starting grab_cereal.sh ... DATE: 2022-05-16 TIME: 04:19:40
[INFO] incrementing serial of zone-files (rpz.* files)
[INFO] FOUND:   12 complete
[INFO] all serial zones incremented to 2022051602
[INFO] completed IN 0:1s


[4'th] TASKs:
starting grab_scp.sh ... DATE: 2022-05-16% TIME: 04:19:41
[INFO] archiving current RPZ-dBase, save in rpz.warnet-ersa.net:/home/rpz-2022-05-16.tar.gz
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz/
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 04:24:54
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[INFO] completed IN 0:13s


TASKs based on 4'th options: DONE
bye!
```
