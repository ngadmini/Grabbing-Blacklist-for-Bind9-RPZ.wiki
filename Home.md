## Welcome to the Grabbing Blacklist for Bind9 RPZ wiki!
> <b>This is the un-official wiki</b><br>
>You are wellcom to update it's content and add new pages to make it great and useful.<br>
>If you have contributed, feel free to add your details below:

## The Output Display
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ ./grab_http.sh 

starting ...
DATE: 2022-04-12        TIME: 02:20:35
PREPARING TASK: Check script is firring by non-root privileges                  DONE
PREPARING TASK: Check capability 'rpz.warnet-ersa.net' for passwordless ssh     DONE
PREPARING TASK: Check programs dependecies on local host                        DONE
PREPARING TASK: Check programs dependecies on 'rpz.warnet-ersa.net'             DONE
PREPARING TASK: Check availability and properties of script-pack                DONE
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
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

Processing TRUST+ CATEGORY with (2) additional remote file(s)
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif                   DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 825.649 entries

Processing ADULT CATEGORY with (3) additional remote file(s)
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif                   DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.506.889 entries.

Processing REDIRECTOR CATEGORY with (2) additional remote file(s)
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.723 entries.

Processing PUBLICITE CATEGORY with (4) additional remote file(s)
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 49.218 entries.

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
    acquired: 834.694 entries.

Processing IPV4 CATEGORY with (2) additional remote file(s)
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 66.941 entries.

Acquired domains (6 CATEGORIES) in summary:
       adult: 4.506.889 entries
        ipv4:    66.941 entries
     malware:   834.694 entries
   publicite:    49.218 entries
  redirector:   108.723 entries
      trust+:   825.649 entries
       TOTAL: 6.392.114 entries

SORT & PRUNE: sorting and pruning sub-domains if domains present                 DONE
Acquired domains (6 CATEGORIES) after sorting and prunning:
       adult: 4.493.329 entries
        ipv4:    66.941 entries
     malware:   529.076 entries
   publicite:    48.827 entries
  redirector:   108.722 entries
      trust+:   764.427 entries
       TOTAL: 6.011.322 entries
completed IN 2:16s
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
       adult: 4.493.329 entries
        ipv4:    66.941 entries
     malware:   485.709 entries
   publicite:    48.549 entries
  redirector:   107.133 entries
      trust+:   758.169 entries
       TOTAL: 5.959.830 entries
completed IN 0:7s


[2'nd] TASKs:
Splitting adult category to 750.000 lines/sub-category
Rewriting all domain lists to RPZ format :
adultaa adultab adultac adultad adultae adultaf ipv4 malware publicite redirector trust+
    rewriting ADULTAA to db.adultaa       :  1.500.002 entries
    rewriting ADULTAB to db.adultab       :  1.500.002 entries
    rewriting ADULTAC to db.adultac       :  1.500.002 entries
    rewriting ADULTAD to db.adultad       :  1.500.002 entries
    rewriting ADULTAE to db.adultae       :  1.500.002 entries
    rewriting ADULTAF to db.adultaf       :  1.486.660 entries
    rewriting IPV4 to db.ipv4             :     66.943 entries
    rewriting MALWARE to db.malware       :    971.420 entries
    rewriting PUBLICITE to db.publicite   :     97.100 entries
    rewriting REDIRECTOR to db.redirector :    214.268 entries
    rewriting TRUST+ to db.trust+         :  1.516.340 entries
                                    TOTAL : 11.852.741 entries
completed IN 0:7s


[3'th] TASKs:
[INFO] incrementing serial of zone files (rpz.* files)
[INFO] found:  11 complete
[INFO] all serial zones incremented to 2022041200

[4'th] TASKs:
[INFO] archiving oldDB, save in root@rpz.warnet-ersa.net:/home/rpz-2022-04-12.tar.gz
[INFO] find and remove old RPZ dBase archive in rpz.warnet-ersa.net:/home
[INFO] syncronizing the latest RPZ dBase to rpz.warnet-ersa.net
[INFO] host: rpz.warnet-ersa.net scheduled for reboot at 02:29:55
[INFO] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort

TASK[s] based on 4'th options: DONE
bye!
```
