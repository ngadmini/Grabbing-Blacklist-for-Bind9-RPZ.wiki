<h1 align="center">wellcome to unofficial wiki</h1>

- [x] we use **passwordless for ssh** so that we don't have to hit password over and over again 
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

starting grab_http.sh v9.1 at Mon 2023-02-06 22:16:20 WIB
PREPARING TASKs: check grab_http.sh is executed by non-root privileges          isOK
PREPARING TASKs: check required debian-packages in local-host: 172.30.252.252   isOK
PREPARING TASKs: check script-pack's properties in local-host: 172.30.252.252   isOK
PREPARING TASKs: check availability of remote-files (in grab_urls)
       url_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             isUP
       url_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          isUP
       url_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          isUP
       url_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         isUP
       url_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        isUP
       url_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               isUP
       url_6: blocklistproject.github.io/..?../porn-nl.txt                      isUP
       url_7: raw.githubusercontent.com/..?../db_trustpositif.txt               isUP
       url_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               isUP
       url_9: v.firebog.net/..?../Easylist.txt                                  isUP
      url_10: v.firebog.net/..?../AdguardDNS.txt                                isUP
      url_11: s3.amazonaws.com/..?../simple_ad.txt                              isUP
      url_12: raw.githubusercontent.com/..?../hostnames.txt                     isUP
      url_13: urlhaus.abuse.ch/..?../rpz                                        isUP
      url_14: v.firebog.net/..?../Prigent-Malware.txt                           isUP
      url_15: blocklistproject.github.io/..?../phishing-nl.txt                  isUP
      url_16: blocklistproject.github.io/..?../malware-nl.txt                   isUP
      url_17: blocklistproject.github.io/..?../ransomware-nl.txt                isUP
      url_18: raw.githubusercontent.com/..?../malware                           isUP
      url_19: raw.githubusercontent.com/..?../firehol_level3.netset             isUP
      url_20: raw.githubusercontent.com/..?../malware.ip                        isUP
      url_21: gist.githubusercontent.com/..?../porn.txt                         isUP
------------------------------
All URLs of remote-files isUP.

PERFORMING TASKs: initiating CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

processing TRUST+ CATEGORY with (2) additional remote-files
      grab_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
      grab_7: raw.githubusercontent.com/..?../db_trustpositif.txt               DONE
    reducing: porn domains and move it's to ADULT CATEGORY                      DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 832.487 entries.

processing ADULT CATEGORY with (2) additional remote-files
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 5.050.092 entries.

processing REDIRECTOR CATEGORY with (2) additional remote-files
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.774 entries.

processing PUBLICITE CATEGORY with (5) additional remote-files
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 51.314 entries.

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
    acquired: 825.508 entries.

processing IPV4 CATEGORY with (2) additional remote-files
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 69.037 entries.

processing raw-domains (6 CATEGORIES) in summary:
       adult: 5.050.092 entries
        ipv4:    69.037 entries
     malware:   825.508 entries
   publicite:    51.314 entries
  redirector:   108.774 entries
      trust+:   832.610 entries
       TOTAL: 6.937.335 entries
  disk-usage:   160,925 Megabytes

PRUNING: sub-domains if there is an it's parent-domain and IPV4 into CIDR blocks if any
       adult: 5.017.289 entries
        ipv4:    57.140 entries
     malware:   561.438 entries
   publicite:    50.890 entries
  redirector:   108.773 entries
      trust+:   767.481 entries
       TOTAL: 6.563.011 entries
  disk-usage:   153,695 Megabytes

[DONE] completed IN 1m:51s:914ms
[WARN] there are still remaining duplicate entries between CATEGORIES
[HINT] consider continue to next TASKs
you have 4 options to proceed to the next task:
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
starting grab_duplic.sh v9.1 at Mon 2023-02-06 22:18:37 WIB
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
       adult: 5.017.289 entries
        ipv4:    57.140 entries
     malware:   527.870 entries
   publicite:    40.230 entries
  redirector:   107.221 entries
      trust+:   743.815 entries
       TOTAL: 6.493.565 entries
  disk-usage:   152,475 Megabytes
[DONE] completed IN 0m:10s:678ms


[2'nd] TASKs:
starting grab_build.sh v9.1 at Mon 2023-02-06 22:18:47 WIB
[INFO] splitting txt.adult to 716.756 lines/sub-category:
txt.adultaa txt.adultab txt.adultac txt.adultad txt.adultae txt.adultaf txt.adultag 
[INFO] rewriting all CATEGORIES to RPZ format
    rewriting txt.adultaa to db.adultaa       :  1.433.514 entries
    rewriting txt.adultab to db.adultab       :  1.433.514 entries
    rewriting txt.adultac to db.adultac       :  1.433.514 entries
    rewriting txt.adultad to db.adultad       :  1.433.514 entries
    rewriting txt.adultae to db.adultae       :  1.433.514 entries
    rewriting txt.adultaf to db.adultaf       :  1.433.514 entries
    rewriting txt.adultag to db.adultag       :  1.433.508 entries
    rewriting txt.ipv4 to db.ipv4             :     57.142 entries
    rewriting txt.malware to db.malware       :  1.055.742 entries
    rewriting txt.publicite to db.publicite   :     80.462 entries
    rewriting txt.redirector to db.redirector :    214.444 entries
    rewriting txt.trust+ to db.trust+         :  1.487.632 entries
                                        TOTAL : 12.930.014 entries
                                   disk-usage :    415,422 Megabytes
[DONE] completed IN 0m:7s:990ms


[3'th] TASKs:
starting grab_cereal.sh v9.1 at Mon 2023-02-06 22:18:55 WIB
[INFO] check availability zone-files: FOUND 12 zone-files (complete)
[INFO] incrementing serial of zone-files:
rpz.adultaa rpz.adultab rpz.adultac rpz.adultad rpz.adultae rpz.adultaf
rpz.adultag rpz.ipv4 rpz.malware rpz.publicite rpz.redirector rpz.trust+                                                                          
[INFO] all serial zone-files incremented to 2023020600
[DONE] completed IN 0m:0s:439ms


[4'th] TASKs:
starting grab_rsync.sh v9.1 at Mon 2023-02-06 22:18:56 WIB
[INFO] check availability: RPZ-dBase and zone-files in local-host: 172.30.252.252           isOK
[INFO] check availability remote-host: rpz.warnet-ersa.net                                  isUP
[INFO] check passwordless ssh compatibility: rpz.warnet-ersa.net                            isOK
[INFO] check availability: /etc/bind/zones-rpz in rpz.warnet-ersa.net                       isOK
[INFO] check required debian-packages in rpz.warnet-ersa.net                                isOK
[INFO] archiving stale RPZ-dBase in rpz.warnet-ersa.net:/home/rpz-20230206-221857.tar.gz    DONE
[HINT] extract with: 'unpigz -v /home/rpz-20230206-221857.tar.gz'
followed by 'tar -xvf /home/rpz-20230206-221857.tar'
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home                   DONE
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz         DONE
[WARN] remote-host: rpz.warnet-ersa.net has scheduled to reboot at 10:23:55 PM WIB
[HINT] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[DONE] completed IN 0m:7s:788ms

TASKs based on 4'th options: DONE
bye!
```
