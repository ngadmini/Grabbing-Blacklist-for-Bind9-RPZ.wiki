## Welcome to the Grabbing Blacklist for Bind9 RPZ wiki!
> <b>This is the un-official wiki</b><br>
>You are wellcom to update it's content and add new pages to make it great and useful.<br>
>If you have contributed, feel free to add your details below:

## The Output Display
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ ./grab_http.sh 

Starting grab_http.sh ... DATE: 2022-04-14 TIME: 22:38:04
PREPARING TASKs: Check script is execute by non-root privileges                 isOK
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

PERFORMING TASKs: Initiating CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

Processing TRUST+ CATEGORY with (2) additional remote file(s)
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif                   DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 825.655 entries.

Processing ADULT CATEGORY with (3) additional remote file(s)
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif                   DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.519.014 entries.

Processing REDIRECTOR CATEGORY with (2) additional remote file(s)
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.738 entries.

Processing PUBLICITE CATEGORY with (4) additional remote file(s)
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 49.396 entries.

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
    acquired: 835.381 entries.

Processing IPV4 CATEGORY with (2) additional remote file(s)
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 67.076 entries.

Acquired domains (6 CATEGORIES) in summary:
       adult: 4.519.014 entries
        ipv4:    67.076 entries
     malware:   835.381 entries
   publicite:    49.396 entries
  redirector:   108.738 entries
      trust+:   825.655 entries
       TOTAL: 6.405.260 entries

PRUNING: sub-domains if domains present and sub-nets into CIDR blocks if any
       adult: 4.505.463 entries
        ipv4:    55.253 entries
     malware:   525.257 entries
   publicite:    49.005 entries
  redirector:   108.737 entries
      trust+:   764.452 entries
       TOTAL: 6.008.167 entries

[INFO] Completed IN 2:4s
WARNING: there are still remaining duplicate entries between domain lists.
         consider continue to next TASKs.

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

[1'st] TASKs:
Starting grab_dedup.sh ... DATE: 2022-04-14 TIME: 22:40:36
[INFO] Eliminating duplicate entries between domain lists
[INFO] FOUND 6 domain lists: adult ipv4 malware publicite redirector trust+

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
       adult: 4.505.463 entries
        ipv4:    55.253 entries
     malware:   482.497 entries
   publicite:    48.728 entries
  redirector:   107.151 entries
      trust+:   758.296 entries
       TOTAL: 5.957.388 entries
[INFO] Completed IN 0:7s


[2'nd] TASKs:
Starting grab_build.sh ... DATE: 2022-04-14 TIME: 22:40:43
[INFO] Splitting adult category to 750.000 lines/sub-category
[INFO] Rewriting all domain lists to RPZ format :
adultaa adultab adultac adultad adultae adultaf adultag ipv4 malware publicite redirector trust+
    rewriting ADULTAA to db.adultaa       :  1.500.002 entries
    rewriting ADULTAB to db.adultab       :  1.500.002 entries
    rewriting ADULTAC to db.adultac       :  1.500.002 entries
    rewriting ADULTAD to db.adultad       :  1.500.002 entries
    rewriting ADULTAE to db.adultae       :  1.500.002 entries
    rewriting ADULTAF to db.adultaf       :  1.500.002 entries
    rewriting ADULTAG to db.adultag       :     10.928 entries
    rewriting IPV4 to db.ipv4             :     55.255 entries
    rewriting MALWARE to db.malware       :    964.996 entries
    rewriting PUBLICITE to db.publicite   :     97.458 entries
    rewriting REDIRECTOR to db.redirector :    214.304 entries
    rewriting TRUST+ to db.trust+         :  1.516.594 entries
                                    TOTAL : 11.859.547 entries
[INFO] Completed IN 0:8s


[3'th] TASKs:
Starting grab_cereal.sh ... DATE: 2022-04-14% TIME: 22:40:51
[INFO] Incrementing serial of zone files (rpz.* files)
[INFO] FOUND:   12 complete
[INFO] ALL serial zones incremented to 2022041422
[INFO] Completed IN 0:0s


[4'th] TASKs:
Starting grab_scp.sh ... DATE: 2022-04-14 TIME: 22:40:51
[INFO] archiving oldDB, save in root@rpz.warnet-ersa.net:/home/rpz-2022-04-14.tar.gz
[INFO] find and remove old RPZ dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz/
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 22:46:01
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[INFO] Completed IN 0:10s


TASKs based on 4'th options: DONE
bye!
```
