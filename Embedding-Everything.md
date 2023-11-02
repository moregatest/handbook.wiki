![Embedding Everything](https://github.com/moregatest/handbook/blob/master/Embedding-Everything.PNG?raw=true)

1. **Embedding Everything**
   - **Objective**: 整合所有可用的資料源。
   - **Method**:
     - **Folder Integration (Dloader)**: 從特定的檔案目錄或資料夾中匯入資料。
     - **Embedding by Stereotype**: 根據資料的特性或分類進行進一步的整合。

2. **Collection Detection and Filtering**
   - **Objective**: 識別出有效的資料集合。
   - **Method**:
     - **Automatic Detection from Folders**: 透過自動化工具或腳本從檔案目錄中辨識並標記collections。
     - **Filtering**: 從自動檢測的collections中，篩選出需要的或符合條件的集合。

3. **Prompt from Collections**
   - **Objective**: 產生有價值的提示或反饋。
   - **Method**:
     - **Data Extraction from Folders**: 從已篩選的collections或檔案目錄中提取相關資訊。
     - **Prompt Generation**: 根據提取的資料，生成相應的提示或反饋。

4. **Database Structure**
   - **Objective**: 建立一個有效的資料存儲結構。
   - **Method**:
     - **Key-Value Pairs**: 考慮建立一個"key-value"型式的資料庫結構，以利於快速查詢和存儲。
     - **Document Type and Content**:
       - **Objective**: 根據不同的文檔類型處理內容並儲存到"docs"資料表。
       - **Method**:
         - **Type Detection**: 自動檢測文檔的類型（例如，PDF, DOCX, TXT等）。
         - **Content Extraction and Storage**: 根據文檔的類型，提取內容並寫入"docs"資料表。
         - **Embedding Indexing**: 對寫入"docs"資料表的內容進行embedding索引，以便於後續的查詢和檢索。

5. **Possible Omissions**:
   - **Data Validation**: 在從檔案目錄匯入或篩選資料前後進行資料驗證，以確保資料的品質和一致性。
   - **Data Backup and Recovery**: 考慮定期備份資料和建立恢復機制，防止資料遺失。
   - **User Interface**: 如果此方案需要使用者互動，考慮建立一個使用者友好的界面。

