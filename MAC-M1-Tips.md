### # 遠端 SSH 操作 Crontab 
```
基於安全原因 MAC預設不允許Crontab操作 也不允許ssh遠端呼叫crontab
所以你必須開放兩個程式的Full Disk Access
cron & sshd-keygen-wrapper
```
![M1 crontab ssh](https://github.com/moregatest/handbook/blob/master/M1-crontab-ssh.PNG?raw=true)

type below:

```
brew update
brew install redis
```

To have launchd start redis now and restart at login:
```
brew services start redis
```

to stop it, just run:

```
brew services stop redis
```

Or, if you don't want/need a background service you can just run:

```
redis-server /usr/local/etc/redis.conf
```

Test if Redis server is running.

```
redis-cli ping
```
If it replies “PONG”, then it’s good to go!

Location of Redis configuration file.

```
/opt/homebrew/etc/redis.conf
```

Uninstall Redis and its files.

```
brew uninstall redis
rm ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```