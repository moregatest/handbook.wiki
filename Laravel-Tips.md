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

# DebugBar的用法
## blade模板也好用
https://github.com/barryvdh/laravel-debugbar
```
Debugbar::info($object);
Debugbar::error('Error!');
Debugbar::warning('Watch out…');
Debugbar::addMessage('Another message', 'mylabel');
```

但有時候 Debuger出不來 那可用 dd($arg1,$arg2,....) 這個函數 千萬別用 var_dump
```
可參考 https://codebriefly.com/laravel-5-6-debugging-dump-dd-functions/
```
或有時候真的都走不通 只能寫log 那
```
//首先確定有沒有引用到log的Favades
use Illuminate\Support\Facades\Log;

//然後在任何你想知道的地方使用 大約如下語法
Log::emergency($message);
Log::alert($message);
Log::critical($message);
Log::error($message);
Log::warning($message);
Log::notice($message);
Log::info($message);
Log::debug($message);

```

#Voyager多語系應用
```
https://docs.laravelvoyager.com/core-concepts/multilanguage
```

# Pluck
Arr::pluck 可以解析出hash構造的陣列的特定值 以陣列回傳
```
$parents = [
    ['parent' => ['id' => 1, 'name' => 'James']],
    ['parent' => ['id' => 8, 'name' => 'Lisa']],
];
Arr::pluck($parents, 'parent.name'); // ['James', 'Lisa']
```

# Optional
## 在調用物件屬性的時候 如果該物件不具備該屬性 不會跳出錯誤
```
print optional($blog->author)->full_name;
```

# UUID
## Str::uuid 可以調用隨機字串 
```
use Illuminate\Support\Str;
echo(string) Str::uuid(); // "2ad4abcc-8adc-47b6-b21e-9e5497a8af1b"
```

# 陣列是否有值
## 用逗號的方式 來做多維陣列是否有值的檢查
```
use Illuminate\Support\Arr;
$blogs = ['blog' => ['title' => 'My blog', 'published' => true]];
$contains = Arr::has($blogs, 'blog.title'); 
// true
$contains = Arr::has($blogs, ['blog.title', 'blog.published']); 
// true
$contains = Arr::has($blogs, ['blog.title', 'blog.author']); 
// false
```

# Slug
## 產生url friendly的字串
```
$slug = Str::slug('Laravel Is Awesome');
$slug: "laravel-is-awesome"
```

# Paths 各種path函數
```
app_path
base_path
config_path
database_path
public_path
resource_path
storage_path

echo storage_path();
// Output:
"C:\Path\To\My\Project\storage"

echo storage_path('attachment.pdf');
// Output:
"C:\Path\To\My\Project\storage\attachment.pdf"
```

#laravel Model 密技
https://medium.com/@JinoAntony/10-hidden-laravel-eloquent-features-you-may-not-know-efc8ccc58d9e
