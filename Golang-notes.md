### colly 為何 RandomDelay 失效
如果沒使用 DomainGlob RandomDelay 就失效 很不合理 但他就是這樣設計

```go
	c.Limit(&colly.LimitRule{
		DomainGlob: "*"+site.Host+"*",
		Parallelism: parallelNum,
		RandomDelay: time.Duration(randomDelay) * time.Second,		
	})
```


### 如何啟用mod 
如果你的專案一開始沒使用mod 但中間要轉換成使用 mod 的libs 則必須執行
```shell
go mod init example.com/hello
```