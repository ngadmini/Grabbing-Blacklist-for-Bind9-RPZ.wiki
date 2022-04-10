## Welcome to the Grabbing Blacklist for Bind9 RPZ wiki!
> <b>This is the un-official wiki</b><br>
>You are wellcom to update it's content and add new pages to make it great and useful.<br>
>If you have contributed, feel free to add your details below:

## The Output Display
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ ./grab_http.sh 

starting ...
DATE: 2022-04-08        TIME: 19:55:00
PREPARING TASK: Check the Remote Files isUP or isDOWN
      urls_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             isUP
      urls_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          isUP
      urls_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          isUP
      urls_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         isUP
      urls_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        isUP
      urls_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               isUP
      urls_6: blocklistproject.github.io/..?../porn-nl.txt                      isUP
      urls_7: raw.githubusercontent.com/..?../db_trustpositif                   isUP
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
------------------------------
All URLS of remote files isUP.

PERFORMING TASK. Initiating CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)     DONE

Processing TRUST+ CATEGORY with (2) additional remote file(s)
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif                   DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 825.644 entries.

Processing ADULT CATEGORY with (3) additional remote file(s)
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif                   DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.476.852 entries.

Processing REDIRECTOR CATEGORY with (2) additional remote file(s)
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.716 entries.

Processing PUBLICITE CATEGORY with (4) additional remote file(s)
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 49.003 entries.

Processing MALWARE CATEGORY with (7) additional remote file(s)
     grab_12: raw.githubusercontent.com/..?../hostnames.txt                     DONE
     grab_13: urlhaus.abuse.ch/..?../rpz                                        DONE
     grab_14: v.firebog.net/..?../Prigent-Malware.txt                           DONE
     grab_15: blocklistproject.github.io/..?../phishing-nl.txt                  DONE
     grab_16: blocklistproject.github.io/..?../malware-nl.txt                   DONE
     grab_17: blocklistproject.github.io/..?../ransomware-nl.txt                DONE
     grab_18: raw.githubusercontent.com/..?../malware                           DONE
      fixing: bads, duplicates and false entries at MALWARE                     DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 833.808 entries.

Processing IPV4 CATEGORY with (2) additional remote file(s)
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 66.556 entries.

Acquired domains (6 CATEGORIES) in summary:
       adult: 4.476.852 entries
        ipv4:    66.556 entries
     malware:   833.808 entries
   publicite:    49.003 entries
  redirector:   108.716 entries
      trust+:   825.644 entries
       TOTAL: 6.360.579 entries

SORT & PRUNE: sorting and pruning sub-domains if domains present                 DONE
Acquired domains (6 CATEGORIES) after sorting and prunning:
       adult: 4.463.289 entries
        ipv4:    66.556 entries
     malware:   528.187 entries
   publicite:    48.612 entries
  redirector:   108.715 entries
      trust+:   764.422 entries
       TOTAL: 5.979.781 entries
completed IN 2:9s
WARNING: there are still remaining duplicate entries between domain lists.
         consider continue to next TASK.

CHOOSE one of the following options :
   1. eliminating duplicate entries between domain lists
   2. option [1] and rewriting all domain lists to RPZ format [db.* files]
   3. options [1,2] and incrementing serial at zone files [rpz.*]
   4. options [1,2,3] and [rsync]ronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
ENTER: [1|2|3|4] or [*] to QUIT 4

[4'th] TASK options chosen
CONTINUED to : ~eliminating duplicate entries between domain lists
               ~rewriting all domain lists to RPZ format [db.* files]
               ~incrementing serial zone files [rpz.*]
               ~[rsync]ronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at HOST: rpz.warnet-ersa.net to abort
Performing task based on 4'th options ...

[1'st] TASK:
Eliminating duplicate entries between domain lists
FOUND 6 domain lists: adult ipv4 malware publicite redirector trust+

eliminating duplicate entries based on IPV4             do nothing
eliminating duplicate entries based on REDIRECTOR       do nothing
eliminating duplicate entries based on ADULT
   STEP 0.2 = deduplicating malware entries             DONE
   STEP 0.3 = deduplicating publicite entries           DONE
   STEP 0.4 = deduplicating redirector entries          DONE
   STEP 0.5 = deduplicating trust+ entries              DONE
eliminating duplicate entries based on PUBLICITE
   STEP 0.2 = deduplicating malware entries             DONE
   STEP 0.4 = deduplicating redirector entries          DONE
   STEP 0.5 = deduplicating trust+ entries              DONE
eliminating duplicate entries based on TRUST+
   STEP 0.3 = deduplicating publicite entries           DONE
   STEP 0.4 = deduplicating redirector entries          DONE
eliminating duplicate entries based on MALWARE
   STEP 0.5 = deduplicating redirector entries          DONE

deduplicating domain lists (6 CATEGORIES) in summary:
       adult: 4.463.289 entries
        ipv4:    66.556 entries
     malware:   484.846 entries
   publicite:    48.334 entries
  redirector:   107.126 entries
      trust+:   758.205 entries
       TOTAL: 5.928.356 entries
completed IN 0:8s


[2'nd] TASK:
Splitting adult category to 750.000 lines/sub-category
Rewriting all domain lists to RPZ format :
adultaa adultab adultac adultad adultae adultaf ipv4 malware publicite redirector trust+
    rewriting ADULTAA to db.adultaa       :  1.500.002 entries
    rewriting ADULTAB to db.adultab       :  1.500.002 entries
    rewriting ADULTAC to db.adultac       :  1.500.002 entries
    rewriting ADULTAD to db.adultad       :  1.500.002 entries
    rewriting ADULTAE to db.adultae       :  1.500.002 entries
    rewriting ADULTAF to db.adultaf       :  1.426.580 entries
    rewriting IPV4 to db.ipv4             :     67.047 entries
    rewriting MALWARE to db.malware       :    969.694 entries
    rewriting PUBLICITE to db.publicite   :     96.670 entries
    rewriting REDIRECTOR to db.redirector :    214.254 entries
    rewriting TRUST+ to db.trust+         :  1.516.412 entries
                                    TOTAL : 11.790.667 entries
completed IN 0:7s


[3'th] TASK:
[INFO] incrementing serial of zone files (rpz.* files)
[INFO] found:  11 complete
[INFO] all serial zones incremented to 2022040801

[4'th] TASK:
[INFO] archiving oldDB, save in root@rpz.warnet-ersa.net:/home/rpz-2022-04-09.tar.gz
[INFO] find and remove old RPZ dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ dBase to rpz.warnet-ersa.net
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 21:49:19
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort

TASK[s] based on 4'th options: DONE
bye!
```
