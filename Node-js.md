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