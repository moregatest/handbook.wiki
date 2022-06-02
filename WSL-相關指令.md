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
```
