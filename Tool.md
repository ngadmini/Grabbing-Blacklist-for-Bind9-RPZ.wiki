use this bash_script to obstain invalid TLD coming from :
   https://raw.githubusercontent.com/alsyundawy/dnstrust-apjii/main/raw/db_trustpositif.txt
## bash_script
run this script to check the changes that occurred in the db_trustpositif.txt.
then modify the grab_regex according to the changes
```shell
#!/usr/bin/env bash
# TAGS
#   tlds_validation.sh
#   v2-alpha
# AUTHOR
#   ngadimin@warnet-ersa.net
# TL;DR
#  capture invalid TLDs in ${_url2}, with exception:
#		- domains with non ASCII character =~ [^\x00-\x7F]
#		- domain with uppercase =~ [A-Z]
#		- domain ended with port number =~ :
#		- ipV4 =~ \.[0-9]{1,}$
#	check it's with: grep -Pn '([^\x00-\x7F]|[A-Z]|:|\.[0-9]{1,}$)' db_trustpositif.txt

set -e
export LC_ALL=C
PATH=/usr/local/bin:/usr/bin:/bin:${PATH}
_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
_reg1="/#/d;s/[A-Z]/\L&/g"
_reg2="s/[A-Z]/\L&/g;/\(:\|\.\)[0-9]\{1,\}$/d"
_url1="http://data.iana.org/TLD/tlds-alpha-by-domain.txt"
_url2="https://raw.githubusercontent.com/alsyundawy/dnstrust-apjii/main/raw/db_trustpositif.txt"

f_tld() { find . -type d -name "tld.*" | sed -r "s/\.\///" | sort; }
f_check() {
	printf "[INFO] check availability remote files\n"
	for _X in "${_url1}" "${_url2}"; do
   	if ! [[ $(curl -so /dev/null -Iw "%{http_code}" "${_X}") =~ ^[02]{3}$ ]]; then
      	printf "[INFO] remote files: %s NOT available\n" "${_X##*/}"
      	return 1
   	fi
	done
}

f_changing() {
	unset ar_tld
	mapfile -t ar_tld < <(f_tld)
	if [[ ${#ar_tld[@]} = 2 ]]; then
		if [[ ${ar_tld[0]} -ot "${ar_tld[1]}" ]]; then
			#	printf "%s older than %s\n" "${ar_tld[0]}" "${ar_tld[1]}"
			mapfile -t ar_old < "${ar_tld[0]}/invalid_tlds.txt"
			mapfile -t ar_new < "${ar_tld[1]}/invalid_tlds.txt"
		elif [[ ${ar_tld[0]} -nt "${ar_tld[1]}" ]]; then
			#	printf "%s newer than %s\n" "${ar_tld[0]}" "${ar_tld[1]}"
			mapfile -t ar_old < "${ar_tld[1]}/invalid_tlds.txt"
			mapfile -t ar_new < "${ar_tld[0]}/invalid_tlds.txt"
		fi

		if [[ ${ar_old[*]} == "${ar_new[*]}" ]]; then
			printf "[INFO] there are NO change in invalid TLDs\n"
		else
			printf "[INFO] there are many changes in invalid TLDs\n"
			printf "you can replace grab_regex line 4 with this regex.txt\n"
		fi
	else
		:
	fi
}

printf "\n[INFO] starting TLDs validation, target:\n%s\n" "${_url2}"
mapfile -t ar_tld < <(f_tld)
if [[ ${#ar_tld[@]} = 2 ]]; then
	if [[ ${ar_tld[0]} -ot "${ar_tld[1]}" ]]; then
		rm -rf "${ar_tld[0]}"
	elif [[ ${ar_tld[0]} -nt "${ar_tld[1]}" ]]; then
		rm -rf "${ar_tld[1]}"
	fi
else
	:
fi

_tlds=$(mktemp -d -t tld.XXXX -p "${_DIR}")
f_check

cd "${_tlds}"
printf "[INFO] identifying invalid TLDs\n"
curl -s "${_url1}" | sed "${_reg1}" >> tlds-alpha-by-domain.txt
curl -s "${_url2}" | sed "${_reg2}" | awk -F. '{print $NF}' | sort -u | grep -Pv "[^\x00-\x7F]" >> tlds_trust.txt
sort {tlds_trust,tlds-alpha-by-domain}.txt | uniq -d > valid_tlds.txt
sort {valid_tlds,tlds_trust}.txt | uniq -u > invalid_tlds.txt
printf "[INFO] there are %'d invalid TLDs\n" "$(wc -l invalid_tlds.txt | awk -F' ' '{printf $(NF-1)}')"
sed ':a;N;$!ba;s/\n/\\\|/g' invalid_tlds.txt | sed 's/^/\/\\.\\\(/;s/$/\\\)\$\/d/' > regex.txt
cd "${_DIR}"
f_changing
printf "please check dir %s for complete result\nbye!\n" "${_tlds##*/}"
exit 0
```
