階層式顯示引用訊息
```php
echo "<!--".$query,"-->\n";
array_walk(debug_backtrace(),create_function('$a,$b','print "<!--{$a[\'function\']}()(".basename($a[\'file\']).":{$a[\'line\']}); -->\n";'));
```
