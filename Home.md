<h1 align="center">wellcome to unofficial wiki</h1>

- [x] we use **passwordless for ssh** so that we don't have to hit password over and over again 
- [x] we use nano editor with the following profile in ~/.nanorc:
```
ngadimin@Q4OS:~/Documents/rpz_workdir$ less ~/.nanorc
set casesensitive
set tabsize 3
set titlecolor red,yellow
```
### The Output Display
```
starting grab_http.sh v10.0 at Fri 2023-06-16 16:57:16 WIB
PREPARING TASKs: check availability configuration file                          isOK
PREPARING TASKs: check grab_http.sh is executed by non-root privileges          isOK
PREPARING TASKs: check required debian-packages in local-host: 172.30.252.251   isOK
PREPARING TASKs: check the actual longest of Top Level Domains                  isOK
PREPARING TASKs: check script-pack's property in local-host: 172.30.252.251     isOK
PREPARING TASKs: check availability of sources-urls (as listed in grab_urls)
       url_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             isUP
       url_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          isUP
       url_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          isUP
       url_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         isUP
       url_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        isUP
       url_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               isUP
       url_6: blocklistproject.github.io/..?../porn-nl.txt                      isUP
       url_7: trustpositif.kominfo.go.id/..?../domains_isp                      isUP
       url_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               isUP
       url_9: v.firebog.net/..?../Easylist.txt                                  isUP
      url_10: v.firebog.net/..?../AdguardDNS.txt                                isUP
      url_11: s3.amazonaws.com/..?../simple_ad.txt                              isUP
      url_12: raw.githubusercontent.com/..?../hostnames.txt                     isUP
      url_13: urlhaus.abuse.ch/..?../rpz                                        isUP
      url_14: blocklistproject.github.io/..?../phishing-nl.txt                  isUP
      url_15: blocklistproject.github.io/..?../malware-nl.txt                   isUP
      url_16: blocklistproject.github.io/..?../ransomware-nl.txt                isUP
      url_17: raw.githubusercontent.com/..?../malware                           isUP
      url_18: gist.githubusercontent.com/..?../raw                              isUP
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

processing TRUST+ CATEGORY with (2) additional sources-url(s)
      grab_1: dsi.ut-capitole.fr/..?../gambling.tar.gz                          DONE
      grab_7: trustpositif.kominfo.go.id/..?../domains_isp                      DONE
    reducing: porn domains and move it's to ADULT CATEGORY                      DONE
      fixing: bads, duplicates and false entries at TRUST+                      DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 941.359 entries.

processing ADULT CATEGORY with (2) additional sources-url(s)
      grab_0: dsi.ut-capitole.fr/..?../adult.tar.gz                             DONE
      grab_6: blocklistproject.github.io/..?../porn-nl.txt                      DONE
      fixing: bads, duplicates and false entries at ADULT                       DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 4.994.584 entries.

processing REDIRECTOR CATEGORY with (2) additional sources-url(s)
      grab_4: dsi.ut-capitole.fr/..?../redirector.tar.gz                        DONE
      grab_5: dsi.ut-capitole.fr/..?../vpn.tar.gz                               DONE
      fixing: bads, duplicates and false entries at REDIRECTOR                  DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 112.678 entries.

processing PUBLICITE CATEGORY with (5) additional sources-url(s)
      grab_3: dsi.ut-capitole.fr/..?../publicite.tar.gz                         DONE
      grab_8: pgl.yoyo.org/..?../serverlist.php?hostformat=nohtml               DONE
      grab_9: v.firebog.net/..?../Easylist.txt                                  DONE
     grab_10: v.firebog.net/..?../AdguardDNS.txt                                DONE
     grab_11: s3.amazonaws.com/..?../simple_ad.txt                              DONE
      fixing: bads, duplicates and false entries at PUBLICITE                   DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 56.283 entries.

processing MALWARE CATEGORY with (7) additional sources-url(s)
      grab_2: dsi.ut-capitole.fr/..?../phishing.tar.gz                          DONE
     grab_12: raw.githubusercontent.com/..?../hostnames.txt                     DONE
     grab_13: urlhaus.abuse.ch/..?../rpz                                        DONE
     grab_14: blocklistproject.github.io/..?../phishing-nl.txt                  DONE
     grab_15: blocklistproject.github.io/..?../malware-nl.txt                   DONE
     grab_16: blocklistproject.github.io/..?../ransomware-nl.txt                DONE
     grab_17: raw.githubusercontent.com/..?../malware                           DONE
      fixing: bads, duplicates and false entries at MALWARE                     DONE
      moving: IP-address entries into IPV4 CATEGORY                             DONE
    acquired: 1.166.510 entries.

processing IPV4 CATEGORY with (0) additional sources-url(s)
      fixing: bads, duplicates and false entries at IPV4                        DONE
    acquired: 28.008 entries.

processing sources-urls (6 CATEGORIES) in summary:
       adult: 4.994.584 entries
        ipv4:    28.008 entries
     malware: 1.166.510 entries
   publicite:    56.283 entries
  redirector:   112.678 entries
      trust+: 1.012.776 entries
       TOTAL: 7.370.839 entries
  disk-usage:   176,958 Megabytes

[DONE] completed IN 2m:26s:370ms
[WARN] there are still remaining :
   - duplicate entries across CATEGORIES
   - sub-domains and it's parent-domain across CATEGORIES
   - ipv4 that can be reduced to a CIDR-block
[HINT] consider continue to next TASKs
you have 4 options to proceed to the next task:
   1) pruning ipv4, duplicate & sub-domain entries across CATEGORIES
   2) option [1] and rewriting ipv4 & domain entries to RPZ format-entry [db.* files]
   3) option [2] and incrementing serial zones [rpz.* files]
   4) option [3] and syncronizing latest [rpz.* and db.*] files to rpz.warnet-ersa.net
      WARNING: remote-host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote-host: rpz.warnet-ersa.net to abort
  ^C) use (Ctrl+C) to quit
please hit: (1|2|3|4) to continue OR (Ctrl+C) to quit
4

[4'th] TASK options chosen
CONTINUED to :
   1) pruning ipv4, duplicate & sub-domain entries across CATEGORIES
   2) rewriting ipv4 & domain entries to RPZ format-entry [db.* files]
   3) incrementing serial zone-files [rpz.*]
   4) syncronizing latest [rpz.* and db.*] files to 'rpz.warnet-ersa.net'
      WARNING: remote-host rpz.warnet-ersa.net will REBOOT due to low memory
               use 'shutdown -c' at remote-host: rpz.warnet-ersa.net to abort
PERFORMING TASKs: based on 4'th options ...

[1'st] TASKs:
starting grab_duplic.sh v10.0 at Fri 2023-06-16 17:00:52 WIB
[INFO] FOUND 6 CATEGORIES: adult ipv4 malware publicite redirector trust+
[PRUNE] duplicate entries across CATEGORIES
pruning duplicate entries based on ADULT
   STEP 0.1 = pruning duplicates ipv4 entries           SKIP
   STEP 0.2 = pruning duplicates malware entries        DONE
   STEP 0.3 = pruning duplicates publicite entries      DONE
   STEP 0.4 = pruning duplicates redirector entries     DONE
   STEP 0.5 = pruning duplicates trust+ entries         DONE
pruning duplicate entries based on IPV4                 do nothing
pruning duplicate entries based on MALWARE
   STEP 2.3 = pruning duplicates publicite entries      DONE
   STEP 2.4 = pruning duplicates redirector entries     DONE
   STEP 2.5 = pruning duplicates trust+ entries         DONE
pruning duplicate entries based on PUBLICITE
   STEP 3.4 = pruning duplicates redirector entries     DONE
   STEP 3.5 = pruning duplicates trust+ entries         DONE
pruning duplicate entries based on REDIRECTOR
   STEP 4.5 = pruning duplicates trust+ entries         DONE
pruning duplicate entries based on TRUST+               do nothing

[PRUNE] IPV4 and sub-domains if parent domain exist across CATEGORIES    DONE
[PRUNE] domains whose TLD is invalid                                     DONE
[PRUNE] turn-back pruned entries to proper CATEGORIES
   turn-back pruned domains entry to ADULT category       : 4.941.281 entries
   turn-back pruned ipv4-addresses to IPV4 category       :    16.920 entries
   turn-back pruned domains entry to MALWARE category     :   555.527 entries
   turn-back pruned domains entry to PUBLICITE category   :    45.021 entries
   turn-back pruned domains entry to REDIRECTOR category  :   110.954 entries
   turn-back pruned domains entry to TRUST+ category      :   914.829 entries
                                                    TOTAL : 6.584.532 entries
                                               disk-usage :   154,718 Megabytes
[DONE] completed IN 1m:37s:953ms


[2'nd] TASKs:
starting grab_build.sh v10.0 at Fri 2023-06-16 17:02:29 WIB
PREPARING TASKs: check availability configuration file                          isOK
[INFO] splitting adult CATEGORY to 705.898 entries/sub-category:
txt.adultaa txt.adultab txt.adultac txt.adultad txt.adultae txt.adultaf txt.adultag 
[INFO] splitting trust+ CATEGORY to 457.415 entries/sub-category:
txt.trust+aa txt.trust+ab 
[INFO] rewriting all domains to RPZ format-entry
    rewriting txt.adultaa to db.adultaa       :  1.411.796 entries
    rewriting txt.adultab to db.adultab       :  1.411.796 entries
    rewriting txt.adultac to db.adultac       :  1.411.796 entries
    rewriting txt.adultad to db.adultad       :  1.411.796 entries
    rewriting txt.adultae to db.adultae       :  1.411.796 entries
    rewriting txt.adultaf to db.adultaf       :  1.411.796 entries
    rewriting txt.adultag to db.adultag       :  1.411.786 entries
    rewriting txt.ipv4 to db.ipv4             :     16.920 entries
    rewriting txt.malware to db.malware       :  1.111.054 entries
    rewriting txt.publicite to db.publicite   :     90.042 entries
    rewriting txt.redirector to db.redirector :    221.908 entries
    rewriting txt.trust+aa to db.trust+aa     :    914.830 entries
    rewriting txt.trust+ab to db.trust+ab     :    914.828 entries
                                        TOTAL : 13.152.196 entries
                                   disk-usage :    422,143 Megabytes
[DONE] completed IN 0m:8s:339ms


[3'th] TASKs:
starting grab_cereal.sh v10.0 at Fri 2023-06-16 17:02:38 WIB
[INFO] check availability configuration file                            isOK
[INFO] check availability zone-files: FOUND 13 zone-files               isOK
[INFO] incrementing serial of zone-files:
rpz.adultaa rpz.adultab rpz.adultac rpz.adultad rpz.adultae rpz.adultaf rpz.adultag
rpz.ipv4 rpz.malware rpz.publicite rpz.redirector rpz.trust+aa rpz.trust+ab                                                                          
[INFO] all serial of zone-files incremented to 2023061602
[DONE] completed IN 0m:0s:738ms


[4'th] TASKs:
starting grab_rsync.sh v10.0 at Fri 2023-06-16 17:02:38 WIB
[INFO] check availability configuration file                                                isOK
[INFO] check availability: RPZ-dBase and zone-files in local-host: 172.30.252.251           isOK
[INFO] check availability remote-host: rpz.warnet-ersa.net                                  isUP
[INFO] check passwordless ssh compatibility: rpz.warnet-ersa.net                            isOK
[INFO] check availability: /etc/bind/zones-rpz in rpz.warnet-ersa.net                       isOK
[INFO] check required debian-packages in rpz.warnet-ersa.net                                isOK
[INFO] archiving stale RPZ-dBase in rpz.warnet-ersa.net:/home/rpz-20230616-170240.tar.gz    DONE
[INFO] find and remove old RPZ-dBase archive in rpz.warnet-ersa.net:/home                   DONE
[INFO] syncronizing the latest RPZ-dBase to rpz.warnet-ersa.net:/etc/bind/zones-rpz         DONE
[WARN] remote-host: rpz.warnet-ersa.net has scheduled to reboot at 05:08:06 PM WIB
[HINT] use 'shutdown -c' at host: rpz.warnet-ersa.net to abort
[DONE] completed IN 0m:27s:562ms

TASKs based on 4'th options: DONE
bye!
```
