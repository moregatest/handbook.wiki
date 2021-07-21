docker 啟動 via local path
```
docker run -p 9000:9000 -v /www:/mnt -t h2non/imaginary -p 9000 -mount /mnt -cors -concurrency 20 -enable-url-source
```
docker 自動重啟
```
docker run -d --name "webpserver" --restart always -p 9000:9000 h2non/imaginary -p 9000 -enable-url-source
#關閉
docker stop webpserver
```

移除相關 containers
```
docker rm $(docker stop $(docker ps -a -q --filter ancestor="h2non/imaginary" --format="{{.ID}}"))
```