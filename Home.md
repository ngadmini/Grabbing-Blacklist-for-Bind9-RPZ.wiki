## Welcome to the Grabbing Blacklist for Bind9 RPZ wiki!
> <b>This is the un-official wiki</b><br>
>You are wellcom to update it's content and add new pages to make it great and useful.<br>
>If you have contributed, feel free to add your details below:

## The Output Display
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ ./grab_http.sh 

starting ...
DATE: 2022-03-17        TIME: 08:53:45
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
--------------------
All URLS of remote file isUP.

PERFORMING TASK. Obtaining CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
 adding IPV4: to accommodate ipv4 entries from the others category              DONE
    obtained: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

Processing for TRUST+ CATEGORY with (2) additional remote file(s)
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif                   DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 825.638 entries.

Processing for ADULT CATEGORY with (3) additional remote file(s)
   Obtaining: Porn domains from adult.tar.gz                                    DONE
   Obtaining: Porn domains from trust+ category                                 DONE
   Obtaining: Porn domains from db_trustpositif                                 DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.369.844 entries.

Processing for REDIRECTOR CATEGORY with (2) additional remote file(s)
   Xtracting: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
   Xtracting: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.712 entries.

Processing for PUBLICITE CATEGORY with (4) additional remote file(s)
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 48.538 entries.

Processing for MALWARE CATEGORY with (7) additional remote file(s)
     grab_12: raw.githubusercontent.com/..?../hostnames.txt                     DONE
     grab_13: urlhaus.abuse.ch/..?../rpz                                        DONE
     grab_14: v.firebog.net/..?../Prigent-Malware.txt                           DONE
     grab_15: blocklistproject.github.io/..?../phishing-nl.txt                  DONE
     grab_16: blocklistproject.github.io/..?../malware-nl.txt                   DONE
     grab_17: blocklistproject.github.io/..?../ransomware-nl.txt                DONE
     grab_18: raw.githubusercontent.com/..?../malware                           DONE
      fixing: bads, duplicates and false entries at MALWARE                     DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 823.004 entries.

Processing for IPV4 CATEGORY with (2) additional remote file(s)
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 67.593 entries.

Acquired domains (6 CATEGORIES) in summary:
       adult: 4.369.844 entries
        ipv4:    67.593 entries
     malware:   823.004 entries
   publicite:    48.538 entries
  redirector:   108.712 entries
      trust+:   825.638 entries
       TOTAL: 6.243.329 entries

SORT & PRUNE: sorting and pruning sub-domains if domains present                 DONE
Acquired domains (6 CATEGORIES) after sorting and prunning:
       adult: 4.356.304 entries
        ipv4:    67.593 entries
     malware:   518.697 entries
   publicite:    48.150 entries
  redirector:   108.711 entries
      trust+:   764.416 entries
       TOTAL: 5.863.871 entries
completed IN 1:55s
WARNING: there are still remaining duplicate entries between domain lists.
         consider continue to next TASK.

CHOOSE one of the following options :
   1. eliminating duplicate entries between domain lists
   2. option [1] and rewriting all domain lists to RPZ format (db.* files)
   3. option [1,2] and incrementing serial at zone files (rpz.* files)
   4. option [1,2,3] and copying latest rpz.* and db.* files to rpz.warnet-ersa.net
ENTER choice number [1-4] or [*] to QUIT        4

4'th TASK option chosen
CONTINUED to : ~eliminating duplicate entries between domain lists
               ~rewriting all domain lists to RPZ format (db.* files)
               ~incrementing serial zone files (rpz.* files)
               ~copying latest rpz.* and db.* files to rpz.warnet-ersa.net
      WARNING: rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote HOST to abort
Performing task based on 4'th option ...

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
       adult: 4.356.304 entries
        ipv4:    67.593 entries
     malware:   475.356 entries
   publicite:    47.874 entries
  redirector:   107.122 entries
      trust+:   758.383 entries
       TOTAL: 5.812.632 entries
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
    rewriting ADULTAF to db.adultaf       :  1.212.610 entries
    rewriting IPV4 to db.ipv4             :     67.595 entries
    rewriting MALWARE to db.malware       :    950.714 entries
    rewriting PUBLICITE to db.publicite   :     95.750 entries
    rewriting REDIRECTOR to db.redirector :    214.246 entries
    rewriting TRUST+ to db.trust+         :  1.516.768 entries
                                    TOTAL : 11.557.693 entries
completed IN 0:6s


[3'th] TASK:
Incrementing serial of zone files (rpz.* files)
FOUND:  11 complete
all serial zones incremented to 2022031703

[4'th] TASK:
Create archive of RPZ dBase on rpz.warnet-ersa.net: /home/rpz-2022-03-17.tar.gz
Find and remove old RPZ's archive file 
Syncronizing the latest RPZ dBase files to rpz.warnet-ersa.net
HOST : rpz.warnet-ersa.net scheduled for reboot at 09:01:31 WIB

TASK[s] based on 4'th options: DONE
bye!
```
