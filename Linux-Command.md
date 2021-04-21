curl 'https://www.tianyancha.com/company/2338476316' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Referer: https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://proxy-ip:port"
curl 'https://www.tianyancha.com/company/2348906507' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://proxy-ip:port"
curl 'https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Referer: https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://proxy-ip:port"

```shell
find /APP/readyscript/pc2-template/ -name "*.php" -exec grep -nH "pcc::str2sql(\$OBJ\['id'" {} \;
```
```shell
find /www/Main/inq.ready-market.com/ -name "*.php" -exec grep -nH "_SESSION\['cinfo'\]" {} \; > log
```
```shell
find /APP/readyscript/pc2-template/ -name "*.php" -exec grep -nH "selfDomainURL" {} \;
```
```shell
find /APP/readyscript/pc2-template/ -name "*.php" -exec grep -nH "selfurl" {} \;
```
大量取代
```shell
find /APP/readyscript/pc2-template/ -name "*.php" | xargs sed -i 's/,selfDomainURL()/,pc::selfDomainURL()/g'
find /APP/readyscript/pc2-template/customized-anko -name "*.php" | xargs sed -i 's/,selfurl()/,pc::selfURL()/g'
find /APP/readyscript/pc2-template/ -name "cart-js" | xargs sed -i 's/js files/src\/js/g'
find /APP/readyscript/pc2-template/ -name "cart-js" | xargs sed -i 's/ilightbox.packed.js/ilightbox.js/g'
```
搜尋某日之後的更新檔案 
```shell
#濾掉有/storage 的檔案
find /var/www/html/tung/globalize-front-laravel7/ -type f -newermt '2020-12-30' |grep -v /storage
#加上時間判斷
find /var/www/html/wave/ -type f -newermt "2020-12-29 10:15:00" |grep -v /storage
#有時候系統時間跟winscp的時間並不會一致 所以要看正確時間 要加上 -ls
find /var/www/html/wave/ -type f -newermt "2020-12-29 10:15:00" -ls |grep -v /storage
```


正規搜尋某類型檔案內的字串 符合正則者 取出並去除重複 
```shell
find /APP/readyscript/pc2-template -name "*.po" -exec grep -E -o 'msgid "[^"]+"' {} \;|grep -E -o '"[^"]+"' | sort |uniq > po.log
```
然後排序 字串最長者在上
```shell
awk '{ print length(), $0 | "sort -nr" }' po.log|uniq  > po-all.log
```
統計單文件重複行的次數 依次數多寡排序(降冪)
```
sort ips.txt | uniq -c | sort -bgr 
```
統計access_log中 ip出現的次數 由小排到大 並指顯示出現超過10次的IP
```
awk '{print $4}' /cache/hcpu-2020-12-22.log  | sort | uniq -c | sort -n |awk '($1 > 10) {print  $2}' > /cache/block-ip.log
```
統計access_log中 ip出現的次數 由小排到大 並指顯示出現超過1次的IP 並查出國籍
```
awk '{print $4}' /cache/hcpu-2020-12-23.log  | sort | uniq -c | sort -n |awk '($1 > 0) {print  $2}'| awk '{printf("%s - ", $1) ; system("geoiplookup \"" $1 "\"")}' > allip.log
```
統計access_log中 ip出現的次數 由小排到大 並指顯示出現超過1次的IP 並查出國籍 只顯示country code
```
awk '{print $4}' /cache/hcpu-2020-12-23.log  | sort | uniq -c | sort -n |awk '($1 > 50) {print  $2}'| awk '{printf("%s ", $1) ; system("geoiplookup \"" $1 "\"")}'| awk '{printf("%s %s \n",$1,$5)}'
```
huge file 參考
https://stackoverflow.com/questions/11173868/efficient-sort-uniq-for-the-case-of-a-large-number-of-duplicates
```shell
awk '{c[$0]++}END{for(l in c){print c[l], l}}' <(find . -type f | xargs cat) | sort -n
//或者
awk '{c[$0]++}END{for(l in c){print c[l], l}}' input.txt | sort -n
```
Check bots success POSTs in apache access log
```shell
awk '$6 ~ /POST/ && $9 ~ /500/ {print $1 " " $7}' /var/log/httpd/access_log | sort | uniq -c | sort -n | tail
```
顯示有POST並且return 500的IP統計
```shell
awk '($14 ~ /Google/ && $9 ~ /500/) {print $7}' /etc/httpd/logs/www.xxx.com.tw-access_log | sort | uniq -c | sort -n
```
找出被googleBot訪問並且return 500的網頁
```shell
awk '$9 ~ /500/ && $4 ~ /24\/Oct/ {print $0}' /var/log/httpd/www.xxx.com.tw-access_log | sort | uniq -c | sort -n 
```
找出10/24日 500的紀錄
```shell
awk '$9 ~ /500/ {print $1 ","$7 ","$4}' /var/log/httpd/www.xxx.com.tw-access_log | sort | uniq -c | sort -n
```
統計500的紀錄 分別已網址 日期作區個
```shell

找出特定區域 符合數個特徵

```shell
cat access-06.log |grep "test.dev.com" |grep "GET / " | grep "rps01"
```

grep CRON /var/log/syslog
```
顯示crontab紀錄
計算最大目錄 第一層目錄
```shell
ls -l | grep ^d | awk '{print $9}' | xargs du -s | sort -n
```

更新node到最新版
```shell
#http://askubuntu.com/questions/426750/how-can-i-update-my-nodejs-to-the-latest-version
sudo npm cache clean -f
sudo npm install -g n
sudo n stable

sudo ln -sf /usr/local/n/versions/node/<VERSION>/bin/node /usr/bin/node 
#To upgrade to latest version (and not current stable) version, you can use
sudo n latest
```

指定route到pppoe並指定gateway
```
http://www.cyberciti.biz/faq/linux-setup-default-gateway-with-route-command/
```

取得IP
```
ifconfig ppp0 | awk '/inet addr/{print substr($2,6)}'
```
取得 mac Address
```
ifconfig eth0 | grep -o -E '([[:xdigit:]]{1,2}:){5}[[:xdigit:]]{1,2}'
```

備份修改過的檔案成update.tgz
```
tar -czvf update.tgz --newer-mtime="3 weeks ago" ./
```

恢復備份
```
tar -zvxpf /home/xxx/backup_20190222.tgz -C /APP  
```
TOP實用集錦
```
c - display absolute path of running process.

```
CURL檢查網站響應時間
```
curl -i -s -w '\nLookup time:\t%{time_namelookup}\nConnect time:\t%{time_connect}\nAppCon time:\t%{time_appconnect}\nRedirect time:\t%{time_redirect}\nPreXfer time:\t%{time_pretransfer}\nStartXfer time:\t%{time_starttransfer}\n\nTotal time:\t%{time_total}\n' -o /dev/null http://www.google.com
```
回應如下
```
Lookup time:    12.528274
Connect time:   12.633878
AppCon time:    0.000000
Redirect time:  0.000000
PreXfer time:   12.633920
StartXfer time: 12.742983
```
curl 檢查反饋碼
```
curl -Is https://www.hopak.com | grep -Fi HTTP/1.1 
```
```
curl 'https://www.tianyancha.com/company/2338476316' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Referer: https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://proxy-ip:port"
curl 'https://www.tianyancha.com/company/2338476316' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Referer: https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://proxy-ip:port"
curl 'https://www.tianyancha.com/company/2348906507' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://proxy-ip:port"
curl 'https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Referer: https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://proxy-ip:port"
```
rsync 範例
```
rsync -avhr --include '*.php' --exclude 'pc2-template' -e "ssh -i /home/user/.ssh/user.pem" /APP/readyscript/ xxx@xxx.ec2.xxx.com:/APP/readyscript/
```

netstat查詢proccess與連入ip
```
netstat -lantp | grep ESTABLISHED | awk '{print $7, $4, $5}' | sort -u |sed 's/[0-9]*\///g'
```

sqlite cli 匯出 csv
```
sqlite3 -header -csv D:\LocoyV9\Data\1630\SpiderResult.db3 "SELECT * FROM \"Content\"" > out.csv
```

清空 fastcgi 快取
```
systemctl reload rh-php71-php-fpm
```

laravel專案檔案目錄權限一鍵安裝
```
https://github.com/arieltoledo/larafolder
```

Wget
```
wget -r -l4 –spider –delete-after –user-agent=”iOS 4_3 – iPhone – Safari 533.17.9″ –timeout=20 --follow-tags=a -D xxx.com.tw https://www.xxx.com.tw

```
Chromium Command Line Switches
```
https://peter.sh/experiments/chromium-command-line-switches/
```