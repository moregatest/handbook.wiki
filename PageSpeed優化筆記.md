## Javascript
### script 儘量使用 async or deter
這兩者的差別是  
```
https://javascript.info/script-async-defer
https://www.growingwiththeweb.com/2014/02/async-vs-defer-attributes.html#script
```

### 不使用document.write 
https://javascript.info/modifying-document
```
var ii = document.createElement('src');
ii.async=true;
ii.src = "<?=dirname($_SERVER['SCRIPT_NAME'])?>/js/riddle.js?q=<?=ip2long($_SERVER['REMOTE_ADDR'])?>";
document.body.append(ii);
```

# CSS

### css link的用法儘量用 rel="preload"
`<LINK rel="preload" as="style" href="/readyscript/pc2-template/RTM-200-TW-CrxconecCompany/css/tab.main-area.css" />`
```
var links = document.getElementsByTagName("link");
for ( var i = 0; i < links.length; i++ ) {
    if("preload" == links[i].getAttribute("rel")){
        links[i].setAttribute("rel",'stylesheet');
    }
}
```

# Image

### Lazy size 

讓圖片在不可視區 延遲載入 這樣html內容較長 圖片載入較多的時候 google會覺得你好棒棒

```
lazysizes is a fast (jank-free), SEO-friendly and self-initializing lazyloader
 for images (including responsive images picture/srcset), iframes, scripts/widgets and much more. 
It also prioritizes resources by differentiating between crucial in view and near view elements to make perceived performance even faster.

https://github.com/aFarkas/lazysizes
https://web.dev/native-lazy-loading/

```
