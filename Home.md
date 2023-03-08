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
starting grab_http.sh v9.6 at Wed 2023-03-08 13:48:56 WIB
PREPARING TASKs: check availability configuration file                          isOK
PREPARING TASKs: check grab_http.sh is executed by non-root privileges          isOK
PREPARING TASKs: check required debian-packages in local-host: 172.30.252.251   isOK
PREPARING TASKs: check script-pack's property in local-host: 172.30.252.251     isOK
PREPARING TASKs: check availability of sources-urls (as listed in grab_urls)
       url_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             isUP
       url_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          isUP
       url_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          isUP
       url_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         isUP
       url_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        isUP
       url_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               isUP
       url_6: blocklistproject.github.io/..?../porn-nl.txt                      isUP
       url_7: raw.githubusercontent.com/..?../txt.trust+                        isUP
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
------------------------------
All URLs of sources-url(s) isUP.

PERFORMING TASKs: initiating CATEGORY of domains
       ADULT: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
    GAMBLING: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
    PHISHING: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
   PUBLICITE: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
  REDIRECTOR: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
         VPN: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
  initiating: adult ipv4 malware publicite redirector trust+ (6 CATEGORIES)

processing ADULT CATEGORY with (2) additional sources-url(s)
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.510.106 entries.

processing REDIRECTOR CATEGORY with (2) additional sources-url(s)
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 108.711 entries.

processing PUBLICITE CATEGORY with (5) additional sources-url(s)
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 49.145 entries.

processing MALWARE CATEGORY with (8) additional sources-url(s)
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
    acquired: 812.600 entries.

processing IPV4 CATEGORY with (2) additional sources-url(s)
     grab_19: raw.githubusercontent.com/..?../firehol_level3.netset             DONE
     grab_20: raw.githubusercontent.com/..?../malware.ip                        DONE
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 67.167 entries.

processing TRUST+ CATEGORY with (1) additional sources-url(s)
      grab_7: raw.githubusercontent.com/..?../txt.trust+                        DONE
    acquired: 764.971 entries.

processing sources-urls (6 CATEGORIES) in summary:
       adult: 4.510.106 entries
        ipv4:    67.167 entries
     malware:   812.600 entries
   publicite:    49.145 entries
  redirector:   108.711 entries
      trust+:   764.971 entries
       TOTAL: 6.312.700 entries
  disk-usage:   149,685 Megabytes

[DONE] completed IN 1m:8s:240ms
[WARN] there are still remaining :
   - duplicate entries across CATEGORIES
   - sub-domain and it's parent-domain exist across CATEGORIES
[HINT] consider continue to next TASKs
you have 4 options to proceed to the next task:
   1) pruning duplicate & sub-domain entries (if parent-domain exist) across CATEGORIES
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
   1) pruning duplicate & sub-domain entries (if parent-domain exist) across CATEGORIES
   2) rewriting all domains to RPZ format-entry [db.* files]
   3) incrementing serial zone-files [rpz.*]
   4) syncronizing latest [rpz.* and db.*] files to 'rpz.warnet-ersa.net'
      WARNING: remote-host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote-host: rpz.warnet-ersa.net to abort
PERFORMING TASKs: based on 4'th options ...

[1'st] TASKs:
starting grab_duplic.sh v9.6 at Wed 2023-03-08 13:50:07 WIB
[INFO] FOUND 6 CATEGORIES: adult ipv4 malware publicite redirector trust+
[PRUNE] duplicate entries across CATEGORIES
pruning duplicate entries based on ADULT
   STEP 0.1 = deduplicating ipv4 entries                SKIP
   STEP 0.2 = deduplicating malware entries             DONE
   STEP 0.3 = deduplicating publicite entries           DONE
   STEP 0.4 = deduplicating redirector entries          DONE
   STEP 0.5 = deduplicating trust+ entries              DONE
pruning duplicate entries based on IPV4                 do nothing
pruning duplicate entries based on MALWARE
   STEP 2.3 = deduplicating publicite entries           DONE
   STEP 2.4 = deduplicating redirector entries          DONE
   STEP 2.5 = deduplicating trust+ entries              DONE
pruning duplicate entries based on PUBLICITE
   STEP 3.4 = deduplicating redirector entries          DONE
   STEP 3.5 = deduplicating trust+ entries              DONE
pruning duplicate entries based on REDIRECTOR
   STEP 4.5 = deduplicating trust+ entries              DONE
pruning duplicate entries based on TRUST+               do nothing

[PRUNE] sub-domains if parent domain exist across CATEGORIES   DONE
   send back pruned sub-domains to: ADULT category             DONE
   send back pruned ipv4-addresses to: IPV4 category           DONE
   send back pruned sub-domains to: MALWARE category           DONE
   send back pruned sub-domains to: PUBLICITE category         DONE
   send back pruned sub-domains to: REDIRECTOR category        DONE
   send back pruned sub-domains to: TRUST+ category            DONE

[INFO] deduplicating and pruning sub-domains in summary:
       adult: 4.501.674 entries
        ipv4:    55.280 entries
     malware:   314.452 entries
   publicite:    38.262 entries
  redirector:   107.112 entries
      trust+:   756.781 entries
       TOTAL: 5.773.561 entries
  disk-usage:   139,896 Megabytes
[DONE] completed IN 1m:6s:565ms


[2'nd] TASKs:
starting grab_build.sh v9.6 at Wed 2023-03-08 13:51:13 WIB
PREPARING TASKs: check availability configuration file                          isOK
[INFO] splitting adult CATEGORY to 643.097 lines/sub-category:
txt.adultaa txt.adultab txt.adultac txt.adultad txt.adultae txt.adultaf txt.adultag 
[INFO] rewriting all domains to RPZ format-entry
    rewriting txt.adultaa to db.adultaa       :  1.286.194 entries
    rewriting txt.adultab to db.adultab       :  1.286.194 entries
    rewriting txt.adultac to db.adultac       :  1.286.194 entries
    rewriting txt.adultad to db.adultad       :  1.286.194 entries
    rewriting txt.adultae to db.adultae       :  1.286.194 entries
    rewriting txt.adultaf to db.adultaf       :  1.286.194 entries
    rewriting txt.adultag to db.adultag       :  1.286.184 entries
    rewriting txt.ipv4 to db.ipv4             :     55.280 entries
    rewriting txt.malware to db.malware       :    628.904 entries
    rewriting txt.publicite to db.publicite   :     76.524 entries
    rewriting txt.redirector to db.redirector :    214.224 entries
    rewriting txt.trust+ to db.trust+         :  1.513.562 entries
                                        TOTAL : 11.491.890 entries
                                   disk-usage :    377,940 Megabytes
[DONE] completed IN 0m:7s:705ms


[3'th] TASKs:
starting grab_cereal.sh v9.6 at Wed 2023-03-08 13:51:21 WIB
[INFO] check availability configuration file                            isOK
[INFO] check availability zone-files: FOUND 12 zone-files               isOK
[INFO] incrementing serial of zone-files:
rpz.adultaa rpz.adultab rpz.adultac rpz.adultad rpz.adultae rpz.adultaf
rpz.adultag rpz.ipv4 rpz.malware rpz.publicite rpz.redirector rpz.trust+                                                                          
[INFO] all serial of zone-files incremented to 2023030802
[DONE] completed IN 0m:0s:659ms


[4'th] TASKs:
starting grab_rsync.sh v9.6 at Wed 2023-03-08 13:51:21 WIB
[INFO] check availability configuration file                                                isOK
[INFO] check availability: RPZ-dBase and zone-files in local-host: 172.30.252.251           isOK
[INFO] check availability remote-host: rpz.warnet-ersa.net                                  isUP
[INFO] check passwordless ssh compatibility: rpz.warnet-ersa.net                            isOK
[INFO] check availability: /etc/bind/zones-rpz in rpz.warnet-ersa.net                       isOK
[INFO] check required debian-packages in rpz.warnet-ersa.net\n                              isOK
[INFO] archiving stale RPZ-dBase in rpz.warnet-ersa.net:/home/rpz-20230308-135123.tar.gz    DONE
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home                   DONE
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz         DONE
[WARN] remote-host: rpz.warnet-ersa.net has scheduled to reboot at 01:56:43 PM WIB
[HINT] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[DONE] completed IN 0m:21s:764ms

TASKs based on 4'th options: DONE
bye!
```
