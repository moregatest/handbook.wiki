# 請求GET
curl https://httpbin.org/anything

# 請求HEAD
curl -I https://httpbin.org/anything
curl --head https://httpbin.org/anything

# 請求POST
curl -X POST https://httpbin.org/anything
curl --request POST https://httpbin.org/anything

# 刪除請求
curl -X DELETE https://httpbin.org/anything
curl --request DELETE https://httpbin.org/anything

# 下載文件
curl -o download.html https://httpbin.org/anything

# 顯示響應HTTP標頭
curl -i https://httpbin.org/anything
curl --include https://httpbin.org/anything

# 跟隨重定向
curl -L https://httpbin.org/anything
curl --location https://httpbin.org/anything

# 定義引薦來源網址
curl -e 'https://www.google.com' https://httpbin.org/anything
curl --referer 'https://www.google.com' https://httpbin.org/anything

# 更改用戶agent
curl -A 'MyBot/1.0' https://httpbin.org/anything
curl --user-agent 'MyBot/1.0' https://httpbin.org/anything

# debugar cURL (mostrar request headers, response headers e response body)
curl -v https://httpbin.org/anything
curl --verbose https://httpbin.org/anything

# 調試器cURL（請求標頭，請求正文，響應標頭和響應正文）
curl --trace curl.log https://httpbin.org/anything
curl --trace-ascii curl.log https://httpbin.org/anything

# 忽略無效的證書
curl -k https://expired.badssl.com
curl --insecure https://expired.badssl.com

# 發送HTTP頭
curl -H 'X-Custom-Header: algum valor' -H 'X-Outro: 123' https://httpbin.org/anything
curl --header 'X-Custom-Header: algum valor' --header 'X-Outro: 123' https://httpbin.org/anything

# POST請求發送名稱和值 (-X POST 是可選的)
curl -d 'name=Jo%C3%A3o+Silva&idade=23' https://httpbin.org/anything
curl -d 'name=Jo%C3%A3o+Silva' -d 'idade=23' https://httpbin.org/anything
curl --data 'name=Jo%C3%A3o+Silva&idade=23' https://httpbin.org/anything

# POST請求在正文中發送JSON (-X POST 是可選的)
curl -d '{"value": "panda"}' -H 'Content-Type: application/json' https://httpbin.org/anything
curl --data '{"value": "panda"}' --header 'Content-Type: application/json' https://httpbin.org/anything

# 上傳文件 (multipart/form-data)
curl -F 'img=@file.png;type=image/png' -F 'name=João Silva' -F 'idade=23' https://httpbin.org/anything
curl --form 'img=@file.png' --form 'name=João Silva' --form 'idade=23' https://httpbin.org/anything

# 上傳二進製文件
curl -H 'Content-Type: image/png' --data-binary @file.png https://httpbin.org/anything
curl -X POST -H 'Content-Type: image/png' -T file.png https://httpbin.org/anything # <-- 內存使用率低的替代方案

# 發送Cookie
curl -b 'Nome=Fulano; Valor=1,+2,+3' https://httpbin.org/anything
curl --cookie 'Nome=Fulano; Valor=1,+2,+3' https://httpbin.org/anything

# 使用文件發送cookie
curl -b cookies.txt https://httpbin.org/anything
curl --cookie cookies.txt https://httpbin.org/anything

# 將cookie寫入文件（cookie jar）
curl -c cookie-jar.txt https://httpbin.org/anything
curl --cookie-jar cookie-jar.txt https://httpbin.org/anything

# 發送用戶名和密碼
curl -u admin:12345 https://httpbin.org/anything
curl --user admin:12345 https://httpbin.org/anything