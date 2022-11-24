## chalice
```python
https://github.com/aws/chalice
#every thing
https://aws.github.io/chalice/topics/index.html

#本地端啟動伺服器
chalice local 

#新增專案
chalice new-project [專案名稱]

#部屬專案 to AWS
chalice deploy

#api-gateway & lambda 細節設定
https://aws.github.io/chalice/topics/configfile.html

#進階佈署方式 - CDK
需要另外安裝 CDK 語法複雜 但可能是支援最全面的
https://aws.github.io/chalice/tutorials/cdk.html

#進階佈署方式 - Terraform
跨平台 好像有點意思
https://aws.github.io/chalice/topics/tf.html

#進階佈署方式 - CloudFormation
不支援s3_event佈署 感覺有點式微
https://aws.github.io/chalice/topics/cfn.html

#chalice 搭配linux可執行指令 (ex:httpx)
來源:https://github.com/projectdiscovery/httpx
專案目錄下建立 vendor 
將httpx拷貝放進去 就可以利用如下方式 取得執行結果 
_tmp = os.popen(cmd).read()
命令路徑直接指定跟目錄即可 ex:
cmd = f"echo '{url}' | ./httpx -silent -title -random-agent -ip -content-length -status-code -web-server -cdn -json -no-color -tech-detect -follow-redirects -no-fallback -asn -rt"

```

## 初始化專案
```
https://github.com/pypa/sampleproject
#說明文件
https://pip.pypa.io/en/stable/user_guide/
```

## 併發最佳解法
```
https://github.com/noxdafox/pebble
```
## test用法
```
https://docs.pytest.org/en/latest/how-to/usage.html#specifying-tests-selecting-tests
```

## 抓instagram
```
https://github.com/arc298/instagram-scraper
```

## jupyter-notebook
```
https://mljar.com/blog/how-to-use-jupyter-notebook/
https://www.datacamp.com/cheat-sheet/jupyter-notebook-cheat-sheet
#必裝 panda dataframe table外掛
python -m pip install itables
#必用 圖表支援
https://lets-plot.org/pages/charts.html?highlight=scatter
#SQL轉Panda
https://sql2pandas.pythonanywhere.com/
#TO WebApp
https://github.com/mljar/mercury
https://github.com/gradio-app/gradio
```
```SHELL
#開啟不需要token或者密碼的jupyterlab 
python -m jupyterlab --ip=* --NotebookApp.token='' --NotebookApp.password=''
```

## Setup Tools
```
https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#working-in-development-mode

[##](https://keep.google.com/u/1/#label/%23) 於開發目錄做開發模式安裝 (可編輯)
python -m pip install -e .

```

## CONDA
```shell
Anaconda指令集

查詢Anaconda版本

輸入: conda -V

輸入: conda --version

 

更新Anaconda版本

輸入: conda update conda

 

更新Spyder版本

輸入: conda update spyder

 

查詢某套件能否通過conda指令來安裝 (ex: numpy套件)

輸入: conda search numpy

 

Anaconda創建虛擬環境 (ex: 環境名稱設置為testEnv)

輸入: conda create --name testEnv python=3.6

輸入: conda create -n testEnv python=3.6

〈補充1〉建置環境還可額外透過anaconda預先安裝基本套件指令參考如下

輸入: conda create --name testEnv python=3.6 anaconda

〈補充2〉將環境建置於指定目錄下指令參考如下，而啟動環境指令則改為activate D:\20200120\testEnv

輸入: conda create --prefix=D:\20200120\testEnv python=3.6 anaconda

 

查詢已建立的所有虛擬環境清單

輸入: conda env list

輸入: conda info --envs

輸入: conda info -e

 

複製已建立的某虛擬環境 (ex: 複製原有虛擬環境testEnv, 並建立testEnv2)

輸入: conda create --name testEnv2 --clone testEnv

輸入: conda create --n testEnv2 --clone testEnv

 

查詢已建立的虛擬環境, 可被安裝的所有套件清單及其各版本顯示

輸入: conda search --full --name testEnv

輸入: conda search --full -n testEnv

 

啟動已建好的虛擬環境

輸入: activate testEnv

✮注意✮ Anaconda新版本(2019.10以後)要加入conda指令在前面

輸入: conda activate testEnv

 

查詢當前已啟動虛擬環境的Python版本

輸入: python --version

 

查詢當前已啟動的虛擬環境

輸入: conda info -envis

 

查詢已啟動的虛擬環境, 已安裝的套件清單及版本

輸入: conda list

 

在已啟動的虛擬環境下安裝所需套件 (ex: numpy套件)

輸入: conda install numpy

 

對於無法透過conda指令來安裝的套件, 可透過pip指令來協助安裝 (ex: numpy套件)

輸入: pip install numpy

 

使用pip指令安裝特定版本的套件(ex: numpy套件)

輸入: pip install numpy==1.13.3

 

退出虛擬環境

輸入: deactivate

✮注意✮ Anaconda新版本(2019.10以後)要加入conda指令在前面

輸入: conda deactivate

 

刪除現有的虛擬環境所有設置及已安裝的所有套件

輸入: conda remove --name testEnv --all

輸入: conda remove -n testEnv --all

〈補充1〉刪除先前建置於指定目錄或者其他硬碟下的虛擬環境及已安裝的所有套件

輸入: conda remove --prefix=D:\20200120\testEnv --all

 

刪除特定虛擬環境的某套件 (ex: numpy套件)

輸入: conda remove --name testEnv numpy

輸入: conda remove -n testEnv numpy

 

刪除整個虛擬環境

輸入: conda env remove --name testEnv

輸入: conda env remove -n testEnv
```