<h1 align="center">wellcome to unofficial wiki</h1>

- [x] we use **no password for sudo,** so that we don't have to hit password over and over again 
```
echo "$USER ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers
```
- [x] we use nano editor with the following profile in ~/.nanorc:
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ less ~/.nanorc
set casesensitive
set tabsize 3
set titlecolor red,yellow
```
## The Output Display
```shell
ngadimin@Q4OS:~/Documents/rpz_workdir$ ./grab_http.sh 

starting grab_http.sh v8.3 at 2022-12-08 21:03:09 WIB
PREPARING TASKs: check grab_http.sh is executed by non-root privileges          isOK
PREPARING TASKs: check required debian-packages in local-host: 192.168.254.243  isOK
PREPARING TASKs: check script-pack's properties in local-host: 192.168.254.243  isOK
PREPARING TASKs: check availability of remote-files (in grab_urls)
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
     urls_21: gist.githubusercontent.com/..?../untrust.txt                      isUP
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
     grab_21: gist.githubusercontent.com/..?../untrust.txt                      DONE
    reducing: porn domains and move it's to ADULT CATEGORY                      DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 799.961 entries.

processing ADULT CATEGORY with (3) additional remote-files
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
      fixing: false entries affecting google translate proxy                    DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 5.043.471 entries.

processing REDIRECTOR CATEGORY with (2) additional remote-files
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.770 entries.

processing PUBLICITE CATEGORY with (5) additional remote-files
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 54.749 entries.

processing MALWARE CATEGORY with (8) additional remote-files
      grab_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
     grab_12: raw.githubusercontent.com/..?../hostnames.txt                     DONE
     grab_13: urlhaus.abuse.ch/..?../rpz                                        DONE
     grab_14: v.firebog.net/..?../Prigent-Malware.txt                           DONE
     grab_15: blocklistproject.github.io/..?../phishing-nl.txt                  DONE
     grab_16: blocklistproject.github.io/..?../malware-nl.txt                   DONE
     grab_17: blocklistproject.github.io/..?../ransomware-nl.txt                DONE
     grab_18: raw.githubusercontent.com/..?../malware                           DONE
      fixing: false entries affecting google translate proxy                    DONE
      fixing: bads, duplicates and false entries at MALWARE                     DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 891.436 entries.

processing IPV4 CATEGORY with (2) additional remote-files
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 67.454 entries.

processing raw-domains (6 CATEGORIES) in summary:
       adult: 5.043.471 entries
        ipv4:    67.454 entries
     malware:   891.436 entries
   publicite:    54.749 entries
  redirector:   108.770 entries
      trust+:   799.961 entries
       TOTAL: 6.965.841 entries
  disk-usage:   161,321 Megabytes

PRUNING: sub-domains if parent-domains present and IPV4 into CIDR blocks if any
       adult: 5.011.038 entries
        ipv4:    55.616 entries
     malware:   589.727 entries
   publicite:    54.309 entries
  redirector:   108.769 entries
      trust+:   735.552 entries
       TOTAL: 6.555.011 entries
  disk-usage:   153,515 Megabytes

[DONE] completed IN 1m:51s:248ms
[WARN] there are still remaining duplicate entries between CATEGORIES
[HINT] consider continue to next TASKs
you have 4 options to proceed to the next step:
   1) eliminating duplicate entries between CATEGORY
   2) option [1] and rewriting all CATEGORIES to RPZ format [db.* files]
   3) options [1,2] and incrementing serial zone-files [rpz.*]
   4) options [1,2,3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: remote-host: rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote-host: rpz.warnet-ersa.net to abort
  ^C) use (Ctrl+C) to quit
please hit: (1/2/3/4) to continue OR (Ctrl+C) to quit
4

[4'th] TASK options chosen
CONTINUED to : 1) eliminating duplicate entries between CATEGORY
               2) rewriting all CATEGORIES to RPZ format [db.* files]
               3) incrementing serial zone-files [rpz.*]
               4) syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: remote-host: rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote-host: rpz.warnet-ersa.net to abort
Performing tasks based on 4'th options ...

[1'st] TASKs:
starting grab_duplic.sh v8.3 at 2022-12-08 21:05:23 WIB
[INFO] eliminating duplicate entries between CATEGORY
[INFO] FOUND 6 CATEGORIES: adult ipv4 malware publicite redirector trust+
eliminating duplicate entries based on ADULT
   STEP 0.1 = deduplicating ipv4 entries                SKIP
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

[INFO] deduplicating raw-domains (6 CATEGORIES) in summary:
       adult: 5.011.038 entries
        ipv4:    55.616 entries
     malware:   556.107 entries
   publicite:    42.902 entries
  redirector:   107.217 entries
      trust+:   712.079 entries
       TOTAL: 6.484.959 entries
  disk-usage:   152,284 Megabytes
[DONE] completed IN 0m:20s:788ms


[2'nd] TASKs:
starting grab_build.sh v8.3 at 2022-12-08 21:05:43 WIB
[INFO] splitting txt.adult to 715.863 lines/sub-category:
txt.adultaa txt.adultab txt.adultac txt.adultad txt.adultae txt.adultaf txt.adultag 
[INFO] rewriting all CATEGORIES to RPZ format
    rewriting txt.adultaa to db.adultaa       :  1.431.728 entries
    rewriting txt.adultab to db.adultab       :  1.431.728 entries
    rewriting txt.adultac to db.adultac       :  1.431.728 entries
    rewriting txt.adultad to db.adultad       :  1.431.728 entries
    rewriting txt.adultae to db.adultae       :  1.431.728 entries
    rewriting txt.adultaf to db.adultaf       :  1.431.728 entries
    rewriting txt.adultag to db.adultag       :  1.431.722 entries
    rewriting txt.ipv4 to db.ipv4             :     55.618 entries
    rewriting txt.malware to db.malware       :  1.112.216 entries
    rewriting txt.publicite to db.publicite   :     85.806 entries
    rewriting txt.redirector to db.redirector :    214.436 entries
    rewriting txt.trust+ to db.trust+         :  1.424.160 entries
                                        TOTAL : 12.914.326 entries
                                   disk-usage :    414,919 Megabytes
[DONE] completed IN 0m:8s:208ms


[3'th] TASKs:
starting grab_cereal.sh v8.3 at 2022-12-08 21:05:52 WIB
[INFO] incrementing serial of zone-files
[INFO] check availability zone-files
[INFO] FOUND: 12 zone-files (complete)
[INFO] all serial zone-files incremented to 2022120803
[DONE] completed IN 0m:0s:347ms


[4'th] TASKs:
starting grab_rsync.sh v8.3 at 2022-12-08 21:05:52 WIB
[INFO] check availability: RPZ-dBase and zone-files in local-host: 192.168.254.243          isOK
[INFO] check availability remote-host: rpz.warnet-ersa.net                                  isUP
[INFO] check passwordless ssh compatibility: rpz.warnet-ersa.net                            isOK
[INFO] check availability: /etc/bind/zones-rpz in rpz.warnet-ersa.net                       isOK
[INFO] check required debian-packages in rpz.warnet-ersa.net                                isOK
[INFO] archiving stale RPZ-dBase in rpz.warnet-ersa.net:/home/rpz-20221208-210554.tar.gz    DONE
[HINT] extract with: 'unpigz -v /home/rpz-20221208-210554.tar.gz'
followed by 'tar -xvf /home/rpz-20221208-210554.tar'
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home                   DONE
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz         DONE
[WARN] remote-host: rpz.warnet-ersa.net scheduled for reboot at 21:10:52 WIB
[HINT] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[DONE] completed IN 0m:8s:71ms


TASKs based on 4'th options: DONE
```
