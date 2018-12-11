階層式顯示引用訊息
```php
echo "<!--".$query,"-->\n";
array_walk(debug_backtrace(),create_function('$a,$b','print "<!--{$a[\'function\']}()(".basename($a[\'file\']).":{$a[\'line\']}); -->\n";'));
```

忽略DNS直接為網域指向特定IP
```php
    function sconnect($service_url,$ip='127.0.0.1'){
        $ch = curl_init($service_url);
        $tmp = parse_url($service_url);        
        $port = $tmp['scheme']=='https'?'433':'80';
        $host = $tmp['host'];
        curl_setopt($ch, CURLOPT_RESOLVE, array(
            "{$host}:{$port}:{$ip}",
        ));
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);        
        $rs = curl_exec($ch);
        curl_close($ch);
        return $rs;
    }
```