
1. **ttok**
   - **功能**: 文本基於令牌的計數和截斷。
   - **來源**: [GitHub - simonw/ttok](https://github.com/simonw/ttok)

2. **shot-scraper**
   - **功能**: 使用Playwright從命令行抓取網頁,已經支援移除自動跳出的(Content Security Policy)宣告
   - **來源**: [shot-scraper.datasette.io](https://shot-scraper.datasette.io/en/stable/)

3. **Readability.js with shot-scraper**
   - **功能**: 使用Readability.js和shot-scraper從命令行提取網頁的核心內容。
   - **來源**: [til.simonwillison.net](https://til.simonwillison.net/shot-scraper/readability)

4. **CLI tools for LLMs**
   - **功能**: 包括`llm`（用於與OpenAI API交互）、`ttok`和`strip-tags`（用於去除HTML標籤）。
   - **來源**: [simonwillison.net](https://simonwillison.net/2023/May/18/cli-tools-for-llms/)

5. **visidata** 
   - console端通吃 csv xslx sqlite的資料讀取器
   - **來源**: [visidata](https://www.visidata.org/docs/)

6. **oha**
   - 網站壓力測試
   - **來源**: [oha](https://github.com/hatoo/oha)

7. **html2text**
   - 網頁轉markdown 這個作者很調皮 readme用舊的 然後偷偷加一堆新功能 可以排除連結和圖片 
   - **來源**: [html2text](https://github.com/Alir3z4/html2text/blob/master/docs/how_it_works.md)
   - **用法**: `python -m html2text --ignore-images`

8. **TTS**
   - 文字轉聲音 已經做到可以參考你輸入的語音 輸出模仿的語音
   - **來源**: [TTS](https://github.com/coqui-ai/TTS)
   - **DMEO**: [huggingface](https://huggingface.co/spaces/coqui/xtts)

9. **sqlite-utils**
   - Python開發的sqlite萬用瑞士刀
   - **來源**: [sqlite-utils](https://github.com/simonw/sqlite-utils)
   - **文件**: [cli-reference](https://sqlite-utils.datasette.io/en/stable/cli-reference.html#insert-files) | [inserting-data-from-files](https://sqlite-utils.datasette.io/en/stable/cli.html#inserting-data-from-files)

10. **Whisper**
   - 聲音轉文字
   - **來源**: [whisper](https://github.com/openai/whisper)
   - **DMEO**: `whisper japanese.wav --language Japanese`

11. **Trafilatura**
   - 爬蟲＋網頁主要內容解析
   - **來源**: [Trafilatura](https://github.com/adbar/trafilatura)
   - **DMEO**: 
```bash
# use the contents of an already existing file
$ cat myfile.html | trafilatura

# alternative syntax
$ < myfile.html trafilatura

# use a custom download utility and pipe it to trafilatura
$ wget -qO- "https://de.creativecommons.org/index.php/was-ist-cc/" | trafilatura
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

```