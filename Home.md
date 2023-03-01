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
ngadimin@Q4OS:~/Documents/rpz_9.x$ ./grab_http.sh

starting grab_http.sh v9.4 at Wed 2023-03-01 22:26:00 WIB
PREPARING TASKs: check grab_http.sh is executed by non-root privileges          isOK
PREPARING TASKs: check required debian-packages in local-host: 172.30.252.251   isOK
PREPARING TASKs: check script-pack's properties in local-host: 172.30.252.251   isOK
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
    acquired: 844.806 entries.

processing ADULT CATEGORY with (2) additional remote-files
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 5.046.680 entries.

processing REDIRECTOR CATEGORY with (2) additional remote-files
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.711 entries.

processing PUBLICITE CATEGORY with (5) additional remote-files
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 52.847 entries.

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
    acquired: 816.098 entries.

processing IPV4 CATEGORY with (2) additional remote-files
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 67.077 entries.

PRUNING: sub-domains if parent-domain exist in the current CATEGORY
         AND pruning ipv4 by turning sub-nets to CIDR blocks
SUMMARY: processing domains source-list (6 CATEGORIES)
       adult: 5.013.681 entries
        ipv4:    55.207 entries
     malware:   557.260 entries
   publicite:    52.416 entries
  redirector:   108.710 entries
      trust+:   785.307 entries
       TOTAL: 6.572.581 entries
  disk-usage:   153,998 Megabytes

[DONE] completed IN 3m:13s:489ms
[WARN] there are still remaining :
   - duplicate entries across CATEGORIES
   - sub-domain and it's parent-domain exist across CATEGORIES
[HINT] consider continue to next TASKs
you have 4 options to proceed to the next task:
   1) remove [duplicate] and [sub-domains if parent-domain exist] across CATEGORIES
   2) option [1] and rewriting all domains to RPZ format-entry [db.* files]
   3) options [1,2] and incrementing serial zone-files [rpz.*]
   4) options [1,2,3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: remote-host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote-host: rpz.warnet-ersa.net to abort
  ^C) use (Ctrl+C) to quit
please hit: (1|2|3|4) to continue OR (Ctrl+C) to quit
4

[4'th] TASK options chosen
CONTINUED to :
   1) remove [duplicate] and [sub-domains if parent-domain exist] across CATEGORIES
   2) rewriting all domains to RPZ format-entry [db.* files]
   3) incrementing serial zone-files [rpz.*]
   4) syncronizing latest [rpz.* and db.*] files to 'rpz.warnet-ersa.net'
      WARNING: remote-host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote-host: rpz.warnet-ersa.net to abort
PERFORMING TASKs: based on 4'th options ...

[1'st] TASKs:
starting grab_duplic.sh v9.4 at Wed 2023-03-01 22:30:20 WIB
[INFO] eliminating duplicate entries across CATEGORIES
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

[INFO] pruning sub-domain entries across CATEGORIES
   pruning sub-domain entries: ADULT category           DONE
   pruning sub-domain entries: IPV4 category            SKIP
   pruning sub-domain entries: MALWARE category         DONE
   pruning sub-domain entries: PUBLICITE category       DONE
   pruning sub-domain entries: REDIRECTOR category      DONE
   pruning sub-domain entries: TRUST+ category          DONE

[INFO] deduplicating and pruning sub-domains in summary:
       adult: 4.996.004 entries
        ipv4:    55.207 entries
     malware:   517.637 entries
   publicite:    41.311 entries
  redirector:   106.947 entries
      trust+:   757.669 entries
       TOTAL: 6.474.775 entries
  disk-usage:   152,099 Megabytes
[DONE] completed IN 1m:0s:647ms


[2'nd] TASKs:
starting grab_build.sh v9.4 at Wed 2023-03-01 22:31:20 WIB
[INFO] splitting adult CATEGORY to 713.715 lines/sub-category:
txt.adultaa txt.adultab txt.adultac txt.adultad txt.adultae txt.adultaf txt.adultag 
[INFO] rewriting all domains to RPZ format-entry
    rewriting txt.adultaa to db.adultaa       :  1.427.430 entries
    rewriting txt.adultab to db.adultab       :  1.427.430 entries
    rewriting txt.adultac to db.adultac       :  1.427.430 entries
    rewriting txt.adultad to db.adultad       :  1.427.430 entries
    rewriting txt.adultae to db.adultae       :  1.427.430 entries
    rewriting txt.adultaf to db.adultaf       :  1.427.430 entries
    rewriting txt.adultag to db.adultag       :  1.427.428 entries
    rewriting txt.ipv4 to db.ipv4             :     55.207 entries
    rewriting txt.malware to db.malware       :  1.035.274 entries
    rewriting txt.publicite to db.publicite   :     82.622 entries
    rewriting txt.redirector to db.redirector :    213.894 entries
    rewriting txt.trust+ to db.trust+         :  1.515.338 entries
                                        TOTAL : 12.894.391 entries
                                   disk-usage :    414,384 Megabytes
[DONE] completed IN 0m:8s:966ms


[3'th] TASKs:
starting grab_cereal.sh v9.4 at Wed 2023-03-01 22:31:29 WIB
[INFO] check availability zone-files: FOUND 12 zone-files (complete)
[INFO] incrementing serial of zone-files:
rpz.adultaa rpz.adultab rpz.adultac rpz.adultad rpz.adultae rpz.adultaf
rpz.adultag rpz.ipv4 rpz.malware rpz.publicite rpz.redirector rpz.trust+                                                                          
[INFO] all serial of zone-files incremented to 2023030104
[DONE] completed IN 0m:0s:451ms


[4'th] TASKs:
starting grab_rsync.sh v9.4 at Wed 2023-03-01 22:31:29 WIB
[INFO] check availability: RPZ-dBase and zone-files in local-host: 172.30.252.251           isOK
[INFO] check availability remote-host: rpz.warnet-ersa.net                                  isUP
[INFO] check passwordless ssh compatibility: rpz.warnet-ersa.net                            isOK
[INFO] check availability: /etc/bind/zones-rpz in rpz.warnet-ersa.net                       isOK
[INFO] check required debian-packages in rpz.warnet-ersa.net                                isOK
[INFO] archiving stale RPZ-dBase in rpz.warnet-ersa.net:/home/rpz-20230301-223131.tar.gz    DONE
[HINT] extract with: 'unpigz -v /home/rpz-20230301-223131.tar.gz'
followed by 'tar -xvf /home/rpz-20230301-223131.tar'
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home                   DONE
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz         DONE
[WARN] remote-host: rpz.warnet-ersa.net has scheduled to reboot at 10:36:37 PM WIB
[HINT] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[DONE] completed IN 0m:7s:760ms

TASKs based on 4'th options: DONE
bye!
```
