### 開箱後必做
```
#安裝 xcode
xcode-select --install
#安裝brew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
安裝完畢後 依照指示 將link掛上去 ex
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/tung/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

#安裝brew後 要安裝其他應用才方便
```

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

brew 管理\安裝
```shell
#安裝 Homebrew
xcode-select --install
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

#安裝 MySQL
#確認將要被安裝的版本：
#terminal 輸入 brew info mysql 可以看到目前 homebrew 預設安裝的 mysql 版本
mysql: stable [版本號]
#(2.a) 安裝預設版本的 mysql：
brew install mysql

#(2.b) 安裝特定版本的 mysql
brew install mysql@5.7

#調出所有服務的狀態
brew services list

#啟動 mysql：
#將要指定的版本號（5.7）加在 mysql 後方，前面還需加上 @
brew services start mysql@5.7

#結束 mysql：
brew services stop mysql@5.7
```