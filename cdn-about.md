利用API清除整站快取
> Purge CloudFlare cache 

> If you want to purge your CloudFlare cache, or if you forgot to go to Development Mode when making changes to your site, you may purge your CloudFlare cache so that these changes appear. You would only want to do this when you *really* want to purge all the static content CloudFlare has stored in the cache for that domain. Purging is not selectively done by file extension or file name.

https://blog.cloudflare.com/cloudflare-tips-frequently-used-cloudflare-ap/

可以透過表頭控制cloudflare cdn rebot是否抓取該頁
> You have caching headers coming from your server in the response (Cache-Control, Expires, etc.) that tell us not to cache the resource. This will cancel out most of CloudFlare's caching ability and Always Online. 

https://support.cloudflare.com/hc/en-us/articles/202238800-Why-is-Always-Online-not-working-

取得Client IP


Extra server variables that are available to cloud flare are:
```php
$_SERVER["HTTP_CF_CONNECTING_IP"] real visitor ip address, this is what you want

$_SERVER["HTTP_CF_IPCOUNTRY"] country of visitor

$_SERVER["HTTP_CF_RAY"] see description here

$_SERVER["HTTP_CF_VISITOR"] this can help you know if its http or https
```
you can use it like this:
```php
if (isset($_SERVER["HTTP_CF_CONNECTING_IP"])) {
  $_SERVER['REMOTE_ADDR'] = $_SERVER["HTTP_CF_CONNECTING_IP"];
}
```
If you do this, and the validity of the visiting IP address is important, you might need to verify that the $_SERVER["REMOTE_ADDR"] contains an actual valid cloudflare IP address, because anyone can fake the header if he was able to connect directly to the server IP.

http://stackoverflow.com/questions/14985518/cloudflare-and-logging-visitor-ip-addresses-via-in-php

CDN的比較
```
http://goldfirestudios.com/blog/135/CDN-Benchmarks%3A-CloudFlare-vs-CloudFront
```