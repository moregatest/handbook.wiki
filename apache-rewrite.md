# 關閉大圖優化
偵測圖檔在.b是否存在 若真 重寫到該檔案
```
RewriteCond %{REQUEST_FILENAME} .*jpg$|.*jpeg$|.*gif$|.*png$ [NC] 
RewriteCond %{REQUEST_URI} !^/Templates/pic/m/.*
RewriteCond %{REQUEST_URI} !^/Templates/pic/.b/.*
RewriteCond %{REQUEST_URI} ^/Templates/pic/.*
RewriteCond %{DOCUMENT_ROOT}/Templates/pic/.b/$1 -f
RewriteRule ([^/]+)$   /Templates/pic/.b/$1 [NC,L]
```