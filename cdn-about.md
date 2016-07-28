利用API清除整站快取
Purge CloudFlare cache >

If you want to purge your CloudFlare cache, or if you forgot to go to Development Mode when making changes to your site, you may purge your CloudFlare cache so that these changes appear. You would only want to do this when you *really* want to purge all the static content CloudFlare has stored in the cache for that domain. Purging is not selectively done by file extension or file name.>
https://blog.cloudflare.com/cloudflare-tips-frequently-used-cloudflare-ap/

You have caching headers coming from your server in the response (Cache-Control, Expires, etc.) that tell us not to cache the resource. This will cancel out most of CloudFlare's caching ability and Always Online. >
https://support.cloudflare.com/hc/en-us/articles/202238800-Why-is-Always-Online-not-working-