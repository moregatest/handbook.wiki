# Laravel Max 
\public\themes\uikit 的 css.js還原方法: 至\resources\views\themes\uikit 開啟處理器

安裝相關套件
```
npm install
```

Running Mix 最小化還原(變更為開發模式)
```
npm run dev
```  
最小化 (產品上線)
```
npm run production
```

資料參考:
https://laravel.com/docs/5.8/mix
https://docs.laravel-dojo.com/laravel/5.5/mix

# Clouldflare
.env 的部分需改成https
```
APP_URL=https:\\xxx.com.tw
```
因為用Flexble的方式 大後方仍適用普通http接clouldflare的訪問
所以得用伺服器設定的方式強迫php覺得request的協定是https
需要.htaccess添加
```
SetEnvIf x-forwarded-proto https HTTPS=on
```

#DebugBar的用法
##blade模板也好用
https://github.com/barryvdh/laravel-debugbar
```
Debugbar::info($object);
Debugbar::error('Error!');
Debugbar::warning('Watch out…');
Debugbar::addMessage('Another message', 'mylabel');
```

#Voyager多語系應用
https://docs.laravelvoyager.com/core-concepts/multilanguage

