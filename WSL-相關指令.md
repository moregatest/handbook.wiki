**用Administrator打開powershell**
```powershell
#取得清單
wsl --list 
#先關才能備份
wsl --shutdown
#備份指令
wsl --export <Image Name> <Export location file name.tar>
#恢復備份
wsl --import <Image Name> <Directory where you want to store the imported image> <Directory where the exported .tar file exists>

#指定預設
wsl --setdefault Ubuntu-22.04

#參考網址
https://github.com/microsoft/WSL/issues/4150
https://github.com/rogvc/wslbridge/blob/main/wslbridge.ps1

```

