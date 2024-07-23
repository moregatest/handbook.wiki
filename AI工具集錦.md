
1. **ttok**
   - **功能**: 文本基於令牌的計數和截斷。
   - **來源**: [GitHub - simonw/ttok](https://github.com/simonw/ttok)

2. **shot-scraper**
   - **功能**: 使用Playwright從命令行抓取網頁, 已支援移除自動跳出的Content Security Policy宣告。
   - **來源**: [shot-scraper.datasette.io](https://shot-scraper.datasette.io/en/stable/)

3. **Readability.js with shot-scraper**
   - **功能**: 使用Readability.js和shot-scraper從命令行提取網頁的核心內容。
   - **來源**: [til.simonwillison.net](https://til.simonwillison.net/shot-scraper/readability)

4. **CLI tools for LLMs**
   - **功能**: 包括`llm`（用於與OpenAI API交互）、`ttok`和`strip-tags`（用於去除HTML標籤）的命令行工具。
   - **來源**: [simonwillison.net](https://simonwillison.net/2023/May/18/cli-tools-for-llms/)
   - pipx安裝:
      ```bash
      # For 0.12 
      pipx install llm  --force --pip-args="aiohttp==3.9.0b0" --pip-args="numpy"
      ```

5. **visidata**
   - **功能**: console端通吃 csv, xslx, sqlite 的資料讀取器。
   - **來源**: [visidata](https://www.visidata.org/docs/)

6. **oha**
   - **功能**: 網站壓力測試工具。
   - **來源**: [oha](https://github.com/hatoo/oha)

7. **html2text**
   - **功能**: 網頁轉markdown。作者在readme中未完全列出所有新功能，例如可排除連結和圖片。
   - **來源**: [html2text](https://github.com/Alir3z4/html2text/blob/master/docs/how_it_works.md)
   - **用法**: `python -m html2text --ignore-images`

8. **GPT-SoVITS**
   - **功能**: 文字轉聲音，支援根據輸入語音模仿輸出。
   - **來源**: [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/docs/cn/README.md)
   - **參考**: [Youtube](https://youtu.be/BDC2aJJFSgE?si=fk1J9DVgMPnEdqCz)

9. **sqlite-utils**
   - **功能**: Python開發的sqlite萬用瑞士刀。
   - **來源**: [sqlite-utils](https://github.com/simonw/sqlite-utils)
   - **文件**: [cli-reference](https://sqlite-utils.datasette.io/en/stable/cli-reference.html#insert-files) | [inserting-data-from-files](https://sqlite-utils.datasette.io/en/stable/cli.html#inserting-data-from-files)

10. **Whisper**
    - **功能**: 聲音轉文字。
    - **來源**: [whisper](https://github.com/openai/whisper)
    - **DEMO**: `whisper japanese.wav --language Japanese`

11. **Parsel** 
    - **功能**: 擷取html內容 用xpath
    - **來源**: [parsel-cli](https://github.com/rmax/parsel-cli) | [參考文件](https://parsel.readthedocs.io/en/latest/usage.html#command-line-interface-tools)
    - **DEMO**: 
      ```bash
      parsel https://www.appliedmaterials.com/us/en/about.html -x "//div[1]/div[2]/div/div/div/div/div[1]/div/div[3]/div[2]" | python -m html2text --ignore-images --ignore-links --ignore-emphasi
      ```

12. **Trafilatura**
    - **功能**: 爬蟲＋網頁主要內容解析工具。
    - **來源**: [Trafilatura](https://github.com/adbar/trafilatura)
    - **DEMO**: 
      ```bash
      # use the contents of an already existing file
      $ cat myfile.html | trafilatura

      # alternative syntax
      $ < myfile.html trafilatura

      # 解析該網頁的主要內容 並保留連結（markdown格式）
      $ wget -qO- "https://de.creativecommons.org/index.php/was-ist-cc/" | trafilatura --link
      ```

13. **Pipreqs**
    - **功能**: 分析專案目錄產生 requirements.txt
    - **來源**: [Pipreqs](https://github.com/bndr/pipreqs)

14. **tmate**
    - **功能**: 生成臨時網域 讓信任端用ssh連線近來
    - **來源**: [tmate](https://tmate.io/)

15. **steampipe - SQLITE外掛之王**
    - **來源**: [steampipe](https://hub.steampipe.io/plugins)

16. **simpleaichat**
    - **來源**: [simpleaichat](https://github.com/minimaxir/simpleaichat) 

    - **簡介**：
     - simpleaichat 是一個 Python 包，用於輕鬆地與聊天應用（如 ChatGPT 和 GPT-4）進行交互。它具有強大的功能，並且代碼複雜性低。

    - **特點**：
     - **簡化的聊天創建**：只需幾行代碼即可創建和運行聊天。
     - **優化的工作流程**：最小化使用的代幣數量，降低成本和延遲。
     - **支持多重獨立聊天**：可以同時運行多個獨立的聊天。
     - **代碼簡潔**：無需深入代碼即可理解其運作原理。
     - **支持異步和工具使用**：包括流式響應和工具的異步支持。
     - **複雜工作流程的創建能力**：例如創建代理（Agents）。

17. **Pyinstaller**
    - **來源**: [Pyinstaller](https://github.com/pyinstaller/pyinstaller) 
    - **簡介**：
     - 跨平台，支持Windows、Mac OS和Linux。
     - 可打包成單一檔案或目錄。
     ```
     pyinstaller -F xxx.py 
     ```
18. **Ollama**
    - **來源**: [Ollama](https://github.com/ollama/ollama) 
    - **簡介**：
     - 本地AI萬用橋接器。
     - 支援Mac Linux

19. **Ripgrep**
    - **來源**: [Ripgrep](https://github.com/BurntSushi/ripgrep) 
    - **簡介**：
     - 高效能的行命令搜索工具，被設計用於快速搜索大型代碼庫。
     - 支援正則表達式，並默認忽略.gitignore中的文件。
     ```
     # 
     # -I 選項告訴 rg 忽略二進制文件。這是因為二進制文件中的文本通常不是人類可讀的，且搜索這些文件可能會產生雜亂的結果。
     # -A 5 是一個後置選項，它指定了在匹配行之後顯示額外的5行。這對於理解匹配上下文很有幫助。
     rg -I -A 5 read_ribbons | llm --system 'explain what read ribbons are' -m gpt-4-turbo
     ```

#### 整合範例

假設你想從一個網頁中提取特定的文章，然後對其進行令牌計數和摘要。你可以使用以下命令：

```bash
# 使用shot-scraper和Readability.js提取文章
shot-scraper javascript "https://example.com/article" "async () => { /* Readability.js code */ }" > article.html

# 使用strip-tags去除HTML標籤
cat article.html | strip-tags > clean_article.txt

# 使用ttok進行令牌計數和截斷
cat clean_article.txt | ttok -t 4000 > truncated_article.txt

# 使用llm生成摘要
cat truncated_article.txt | llm --system 'summary bullet points' > summary.txt

# html2text 示範
wget -qO- "https://www.anko.com.tw" | python -m html2text --ignore-images --ignore-links --ignore-emphasi

#完整示範
wget -qO- "https://xxx.com/deputy/product.php" | python -m html2text --ignore-images --ignore-links --ignore-emphasi | llm -t b2bkeywordExtract

#WSL UBUNTU環境下調出chrome一周內瀏覽的網址紀錄 
cd /mnt/c/Users/{username}/AppData/Local/Google/Chrome/User\ Data/Default/
sqlite-utils History "select url, title, last_visit_time from urls where datetime(last_visit_time/1000000-11644473600, 'unixepoch', 'localtime') >= date('now', 'weekday 0', '-7 days') ORDER BY last_visit_time desc" | jq

#用trafilatura自動解析網站sitemap給出清單 再過濾網址特徵
trafilatura --sitemap "https://www.xxx.com.tw/" --list |grep "https://www.xxx.com.tw/en/"

```