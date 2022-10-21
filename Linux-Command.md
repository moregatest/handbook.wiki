### find範例
```shell
find /xxx/ -name "*.php" -exec grep -nH "pcc::str2sql(\$OBJ\['id'" {} \;
```
```shell
find /xxx/ -name "*.php" -exec grep -nH "_SESSION\['cinfo'\]" {} \; > log
```
```shell
find /xxx/ -name "*.php" -exec grep -nH "selfDomainURL" {} \;
```
```shell
find /xxx/ -name "*.php" -exec grep -nH "selfurl" {} \;
```
### 大量取代
```shell
find /APP/xxx/ -name "*.php" | xargs sed -i 's/,selfDomainURL()/,pc::selfDomainURL()/g'
find /APP/xxx/ -name "*.php" | xargs sed -i 's/,selfurl()/,pc::selfURL()/g'
find /APP/xxx/ -name "cart-js" | xargs sed -i 's/js files/src\/js/g'
find /APP/xxx/ -name "cart-js" | xargs sed -i 's/ilightbox.packed.js/ilightbox.js/g'
find /APP/xxx/ -name "history.show.php" |xargs sed -i 's/\$item\[sheet\]/\$item\['\''sheet'\''\]/g'

```
### 搜尋某日之後的更新檔案 
```shell
#濾掉有/storage 的檔案
find /xxx/ -type f -newermt '2020-12-30' |grep -v /storage
#加上時間判斷
find /var/www/html/wave/ -type f -newermt "2020-12-29 10:15:00" |grep -v /storage
#有時候系統時間跟winscp的時間並不會一致 所以要看正確時間 要加上 -ls
find /var/www/html/wave/ -type f -newermt "2020-12-29 10:15:00" -ls |grep -v /storage
```

### 排除日期 分析日誌錯誤 排除重複 取得錯誤清單
```shell
cat /var/log/messages |grep php |awk '{print substr($0,43)}' | sort | uniq -c
#只取Deprecated錯誤
awk '($0 ~ /Deprecated/) {print substr($0,28)}' /var/opt/rh/rh-php73/log/php-fpm/www-error.log | sort | uniq -c
```

### 正規搜尋某類型檔案內的字串 符合正則者 取出並去除重複 
```shell
find /xxx -name "*.po" -exec grep -E -o 'msgid "[^"]+"' {} \;|grep -E -o '"[^"]+"' | sort |uniq > po.log
```
#### 然後排序 字串最長者在上
```shell
awk '{ print length(), $0 | "sort -nr" }' po.log|uniq  > po-all.log
```
#### 統計單文件重複行的次數 依次數多寡排序(降冪)
```shell
sort ips.txt | uniq -c | sort -bgr 
```
#### 統計access_log中 ip出現的次數 由小排到大 並指顯示出現超過10次的IP
```shell
awk '{print $4}' /cache/hcpu-2020-12-22.log  | sort | uniq -c | sort -n |awk '($1 > 10) {print  $2}' > /cache/block-ip.log
```
### 統計access_log中 ip出現的次數 由小排到大 並指顯示出現超過1次的IP 並查出國籍
```shell
awk '{print $4}' /cache/hcpu-2020-12-23.log  | sort | uniq -c | sort -n |awk '($1 > 0) {print  $2}'| awk '{printf("%s - ", $1) ; system("geoiplookup \"" $1 "\"")}' > allip.log
```
統計access_log中 ip出現的次數 由小排到大 並指顯示出現超過1次的IP 並查出國籍 只顯示country code
```shell
awk '{print $4}' /cache/hcpu-2020-12-23.log  | sort | uniq -c | sort -n |awk '($1 > 50) {print  $2}'| awk '{printf("%s ", $1) ; system("geoiplookup \"" $1 "\"")}'| awk '{printf("%s %s \n",$1,$5)}'
```
### huge file 參考
https://stackoverflow.com/questions/11173868/efficient-sort-uniq-for-the-case-of-a-large-number-of-duplicates
```shell
awk '{c[$0]++}END{for(l in c){print c[l], l}}' <(find . -type f | xargs cat) | sort -n
//或者
awk '{c[$0]++}END{for(l in c){print c[l], l}}' input.txt | sort -n
```
### csv資料整理
```shell
#掃描將當下目錄的csv檔案 將;取代成Tab
find ./ -name "*.csv" | xargs sed -i "s/;/$(printf '\t')/g"
#分析所有 csv 檔案 將裡面有 http 特徵的 解析出來並結合成一個檔案
find ./ -name "*.csv" -exec grep "http" {} \; > /mnt/c/kompass2.csv
#逐行分析 kompass2.csv 已tab分隔欄位 取出第一欄與第四欄 結合成另一個檔案
awk 'BEGIN {FS="\t"}; {print $1 "\t" $4}' /mnt/c/kompass2.csv > /mnt/c/kompass3.csv
#將各行排序 移除重複
sort /mnt/c/kompass3.csv | uniq -u > /mnt/c/kompassv4.csv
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

### 顯示crontab執行紀錄
```
grep CRON /var/log/syslog
```

### 計算最大目錄 第一層目錄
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

### 指定route到pppoe並指定gateway
```shell
http://www.cyberciti.biz/faq/linux-setup-default-gateway-with-route-command/
```

### 取得IP
```shell
ifconfig ppp0 | awk '/inet addr/{print substr($2,6)}'
```
### 取得 mac Address
```shell
ifconfig eth0 | grep -o -E '([[:xdigit:]]{1,2}:){5}[[:xdigit:]]{1,2}'
```

### TAR備份
備份修改過的檔案成update.tgz
```shell
tar -czvf update.tgz --newer-mtime="3 weeks ago" ./
```

find new files & tar 
```shell
find /APP/ -type f -name "*.php" -newermt "2021-11-24 10:15:00" -exec tar -rvf /home/tung/php73Update.tar {} \;
```

恢復備份
```shell
tar -zvxpf /home/xxx/backup_20190222.tgz -C /APP  
```

### CURL檢查網站響應時間
```shell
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
```shell
curl -Is https://www.hopak.com | grep -Fi HTTP/1.1 
```
```shell
curl 'https://www.tianyancha.com/company/2338476316' -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:87.0) Gecko/20100101 Firefox/87.0' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8' -H 'Accept-Language: en-US,en;q=0.5' --compressed -H 'Referer: https://www.tianyancha.com/search?key=%E5%B9%BF%E5%B7%9E%E5%B7%B4%E8%BE%BE%E7%B2%BE%E5%AF%86%E5%88%80%E5%85%B7%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' -H 'Pragma: no-cache' -H 'Cache-Control: no-cache'  -x "http://203.91.121.212:3128"
```
### rsync 範例
```shell
rsync -avhr --include '*.php' --exclude 'pc2-template' -e "ssh -i /home/user/.ssh/user.pem" /APP/readyscript/ xxx@xxx.ec2.xxx.com:/APP/readyscript/
```

### netstat查詢proccess與連入ip
```shell
netstat -lantp | grep ESTABLISHED | awk '{print $7, $4, $5}' | sort -u |sed 's/[0-9]*\///g'
#Listing Apache processes with ps
ps auxw | grep httpd | grep -v grep

#Counting running Apache processes in Linux
ps -auxw | grep httpd | grep -v grep | wc -l

#Listing Apache connections sort by IP
ss -ant |grep -E ':80|:443'|grep ESTAB| awk '{print $5}' | cut -d":" -f1 | sort | uniq -c | sort -nr

#active internet connections on the server on port 80 & 443
ss -ant | grep -E ':80|:443'

```

### 計算網站服務的連線數(apache | nginx)
```
netstat -ant | grep -E ':80|:443' | wc -l
ss -ant | grep -E ':80|:443' | wc -l
```

### sqlite 修復 
```shell
#database disk image is malformed
sqlite3 broken.db ".recover" | sqlite3 new.db
```

### sqlite cli 匯出 csv
```shell
sqlite3 -header -csv D:\LocoyV9\Data\1630\SpiderResult.db3 "SELECT * FROM \"Content\"" > out.csv
```

清空 fastcgi 快取
```shell
systemctl reload rh-php71-php-fpm
systemctl restart php7.4-fpm.service
```

laravel專案檔案目錄權限一鍵安裝
```shell
https://github.com/arieltoledo/larafolder
```

### Wget
```shell
wget -r -l4 –spider –delete-after –user-agent=”iOS 4_3 – iPhone – Safari 533.17.9″ –timeout=20 --follow-tags=a -D xxx.com.tw https://www.xxx.com.tw

```
Chromium Command Line Switches
```
https://peter.sh/experiments/chromium-command-line-switches/
```

多SSH並行 parallel-ssh
```shell
parallel-ssh -p 3 -P --hosts "./sshHosts.txt" --user xxx -x "-i .ssh/xxx.pem" "echo 'https://www.tianyancha.com/company/2338476316' | httpx  -silent -title -random-agent -ip -content-length -status-code -web-server -verbose -cdn -json -no-color -tech-detect -follow-redirects -no-fallback"
```

多SSH並行 orgalorg
```shell
#TODO sudo 待解決
#execute cmd
orgalorg -o ./readyscriptHost.lst -u yourAccount -C "ls /your_path -la |grep GeoIP2-City"
#upload
orgalorg -o ./readyscriptHost.lst -u yourAccount -r / -U /some_path/def/GeoIP2-City.mmdb
```

gospider or httpx用法
```shell
#httpx 分析是否有多語系宣告
echo www.example.com | httpx -silent -match-string hreflang
#gospider往下爬的用法 加上 --other-source 
gospider -s https://www.example.com --js --other-source
```

RDS Kill mysql process
```sql
#https://www.pixelite.co.nz/article/finding-and-killing-long-running-mysql-queries/
SELECT CONCAT('CALL mysql.rds_kill(',id,');')
FROM information_schema.processlist
WHERE user='drupal'
```

pm2 與 laravel 的順暢工作 用listen ex:
```
apps:
  - name: pm2-proxy-worker
    script: artisan
    watch: false
    interpreter: php
    args: "queue:listen --tries=1 --timeout=0 --delay=3  --memory=256"
    restart_delay: 3000
    error_file: ./storage/logs/queue.error.log
    out_file: ./storage/logs/queue.out.log
    pid_file: ./storage/app/queue.pid      

```
### MYSQL編碼 兼容表情符號
```
utf8mb4
utf8mb4_general_ci
```

### cat + xargs + python cli 範例
```shell
#其中 -P2 代表同時開兩個線程 如果是 -P0 就是代表無限開火 慎用
cat data/teDomain2.list | xargs -L1 -P2 python -m src.siteinfo.cli -vv -s
```
