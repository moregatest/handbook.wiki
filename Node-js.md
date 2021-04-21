開發nodejs的程式 最好是建立project
建立project的方式
```shell
#建立目錄
mkdir project1
#進入目錄
cd project1
#建立專案相關結構
npm init
```

然後 就可以安裝 project相關的類庫 ex:
```shell
npm install proxy-lists --save
```

overnesting 解釋
```
nodejs很常用callback 當太多的callback callback 你的程式碼會變成一顆很難閱讀的大洋蔥 難以閱讀

可參考
http://ball.logdown.com/posts/199525-super-annoying-nodejs-study-notes-async
```
Command Line開發相關
```
https://developer.atlassian.com/blog/2015/11/scripting-with-node/
```

如果node無異常訊息反餽即跳出
```
http://stackoverflow.com/questions/19882344/node-js-server-crashing-without-error-message
process.on('uncaughtException', function (exception) {
  console.log(exception); // to see your exception details in the console
  // if you are on production, maybe you can send the exception details to your
  // email as well ?
});
```
程序管理 pm2 
```
pm2 可以讓 node 服務 crash 掉之後，自動幫我們重啟
pm2 可以在 server 重啟之後，自動幫我們重啟
pm2 可利用 CPU 多核，開啟多程序，已達到類似負載平衡的效果
Graceful reload 可達成類似 rolling upgrade 的效果，0 downtime 升級
多程序多服務，可提升處理 request 的速度
可設定 cron 排程自動重啟時間
pm2 提供多項資訊，包含已重啟次數、 CPU 用量、 memory 用量, process id, 等等…
pm2 可以在指定的條件下，自動幫我們重啟，條件可以是’up time’, ‘已使用多少 memory’, 等等…,
pm2 可以幫我們整理 log, 讓 log 以我們想要的週期分割檔案，並保存我們想要的數量，若有超過，自動刪除。
pm2 提供簡單的部署方式，可一次性部署到多台 server
pm2 可與 CD / CD 工具做結合， CI / CD 部署也沒有問題

# 启动并把程序加入list中
pm2 start [xxx.js]
# 查看程序列表
pm2 list
# 查看单个程序详细信息
pm2 show [name]
# 停止程序
pm2 stop www
# pm2 restart [xxx]
再次运行list中的程序
# 删除列表中的程序
pm2 delete [xxx]
```
[說明](https://medium.com/learn-or-die/%E5%A5%BD-pm2-%E4%B8%8D%E7%94%A8%E5%97%8E-fc7434cc8821)
