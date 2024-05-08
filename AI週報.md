所有人都在關注人工智慧領域無利可圖的支出會持續多久。[H100 的租賃價格每個月都在下降，](https://www.semianalysis.com/p/ai-cloud-tco-model)[中型集群的](https://www.semianalysis.com/p/ai-cloud-tco-model)可用性正在以合理的價格快速增長。儘管如此，顯然需求動力仍然強勁。雖然大型科技公司仍然是最大的買家，但[全球範圍內越來越多樣化的買家名單仍在連續增加 GPU 採購量](https://www.semianalysis.com/p/accelerator-model)。[](https://www.semianalysis.com/p/ai-cloud-tco-model)[](https://www.semianalysis.com/p/accelerator-model)

大多數繁榮並不是由於任何形式的收入成長，而是由於基於對未來業務的夢想而急於建立更大的模型。大多數人心中的明確目標是趕上甚至超越 OpenAI。如今，許多公司距離 OpenAI 在 Chatbot ELO 中最新的 GPT-4 僅有很短的距離，並且在上下文長度和[視訊](https://www.youtube.com/watch?v=wa0MT8OwHuk)模式等某些方面，一些公司已經處於領先地位。

[

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4bf91480-95ad-409e-9cfb-9ccdcb7c5241_1579x954.png)



](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4bf91480-95ad-409e-9cfb-9ccdcb7c5241_1579x954.png)

資料來源：[SemiAnalysis](https://www.semianalysis.com/) 、[ArtificialAnalysis.ai](https://artificialanalysis.ai/)

很明顯，只要有足夠的運算能力，最大的科技公司就可以與 OpenAI 的 GPT-4 相提並論。據傳 Gemini 2 Ultra 在各方面都超越了 GPT-4 Turbo。此外，Meta 的 Llama 3 405B 在開源的同時也將與 GPT-4 相匹配，這意味著任何可以租用 H100 伺服器的人都可以使用 GPT-4 級智慧。

## **東方鳳凰**

迅速迎頭趕上的不僅是大型科技公司。昨天，中國的[DeepSeek](https://www.deepseek.com/)開源了一款新模型，它的運行成本比 Meta 的 Llama 3 70B 更便宜，而且性能更好。雖然該模型更適合中文查詢（分詞器/訓練資料集）和政府對某些想法的審查，但它也恰好在[程式碼（HumanEval）和數學（GSM 8k）的通用語言中獲勝](https://github.com/deepseek-ai/DeepSeek-V2/blob/main/deepseek-v2-tech-report.pdf)。

此外，定價非常便宜。 Deepseek 的模型明顯比任何其他競爭模型便宜。他們的定價甚至超越了[正在進行的創投競逐，這些創投投資於推理 API 供應商，而這些提供者在服務 Meta 和 Mistral 模式時賠錢](https://www.semianalysis.com/p/inference-race-to-the-bottom-make)。

[

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2a58c633-f733-4bdf-91a7-f56f7fea79c0_1552x1030.png)



](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2a58c633-f733-4bdf-91a7-f56f7fea79c0_1552x1030.png)

資料來源：[SemiAnalysis](https://www.semianalysis.com/) 、[ArtificalAnalysis.ai](https://artificialanalysis.ai/) 、各種模型基準

DeepSeek 聲稱，8 個[H800](https://www.semianalysis.com/p/nvidias-new-china-ai-chips-circumvent) GPU 的單一節點可以實現每秒超過 50,000 個解碼令牌的峰值吞吐量（或在具有 disagg 預先填充的節點中實現 100k 預填充）。僅根據輸出代幣的 API 報價，每個節點每小時的收入為 50.4 美元。在中國，8xH800 節點的成本約為每小時 15 美元，因此假設利用率完美，每台伺服器每小時可賺取 35.4 美元，即毛利率高達 70% 以上。

即使假設伺服器從未完美利用，且批量大小低於峰值能力，DeepSeek 仍有足夠的賺錢空間，同時壓垮其他人的推理經濟學。 Mixtral、Claude 3 Sonnet、Llama 3 和 DBRX 已經擊敗了 OpenAI 的 GPT-3.5 Turbo，但這是棺材上的釘子。

更有趣的是 DeepSeek 推向市場的新穎架構。他們沒有效法西方公司的做法。有全新的創新。他們的模型有 160 多位專家，每個前向傳遞有 6 位專家。總參數為 2,360 億個，每個前向傳遞有 210 億個活躍參數。此外，DeepSeek 實現了一種新穎的多頭潛在註意力機制，他們聲稱該機制比其他形式的注意力具有更好的擴展性，同時也更準確。

[

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8aac5f93-78c8-4b1a-8cef-98fd92e3e05b_1526x619.png)



](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8aac5f93-78c8-4b1a-8cef-98fd92e3e05b_1526x619.png)

來源：[DeepSeek](https://github.com/deepseek-ai/DeepSeek-V2/blob/main/deepseek-v2-tech-report.pdf)

[

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd02cf5c0-065d-4f7a-86c1-c383fc212ce2_1323x285.png)



](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd02cf5c0-065d-4f7a-86c1-c383fc212ce2_1323x285.png)

來源：[DeepSeek](https://github.com/deepseek-ai/DeepSeek-V2/blob/main/deepseek-v2-tech-report.pdf)

他們使用 8.1 兆個代幣訓練模型。 DeepSeek V2 能夠達到令人難以置信的訓練效率，其模型表現優於其他開放模型，計算量僅為 Meta 的 Llama 3 70B 的<sup><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">1/5 。</font></font></sup>對於那些追蹤的人來說，DeepSeek V2 訓練所需的失敗[<sup><font style="vertical-align: inherit;">次數</font></sup>](https://www.semianalysis.com/p/gpt-4-architecture-infrastructure)[是 GPT-4 的](https://www.semianalysis.com/p/gpt-4-architecture-infrastructure)[1/20](https://www.semianalysis.com/p/gpt-4-architecture-infrastructure)，而表現卻相差不遠。

[

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9b80a125-64d6-4a7b-9a40-02cf09a01943_1564x1049.png)



](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9b80a125-64d6-4a7b-9a40-02cf09a01943_1564x1049.png)

資料來源：[SemiAnalysis](https://www.semianalysis.com/) 、[ArtificalAnalysis.ai](https://artificialanalysis.ai/) 、各種模型公告

這些結果顯示中國企業現在也具有競爭力。[此外，就共享的資訊和細節而言，這篇論文可能是今年最好的一篇。](https://github.com/deepseek-ai/DeepSeek-V2/blob/main/deepseek-v2-tech-report.pdf)

雖然國外的競爭對OpenAI來說是一個挑戰，但他們最大的合作夥伴也是他們最要提防的。

## **微軟有承諾嗎？**

微軟直接為 OpenAI 投入了超過 100 億美元的資本支出，但他們並沒有將大部分 GPU 能力用於 OpenAI。微軟計劃[每年在人工智慧資料中心上花費超過 500 億美元，其中大部分](https://www.semianalysis.com/p/google-ai-infrastructure-supremacy)將用於內部工作負載。其中大部分都是為了在自己的產品和服務中部署 OpenAI 模型進行推理，但這種情況正在改變。

由於 OpenAI 的怪異結構，微軟被迫尋找應急計劃。 OpenAI 是一個非營利組織，主要目標是創造安全且造福全人類的通用人工智慧 (AGI)。[OpenAI 可以而且將會打破微軟能夠存取 OpenAI 模型的協議，而微軟的追索權為零。](https://openai.com/our-structure)

> 雖然我們與 Microsoft 的合作關係包括數十億美元的投資，但 OpenAI 仍然是一家完全獨立的公司，由 OpenAI Nonprofit 管理。微軟是無投票權的董事會觀察員，沒有控制權。
> 
> AGI 明確地包含在所有商業和智慧財產權授權協議中。
> 
> 董事會決定我們何時實現 AGI。再次強調，AGI 指的是一個高度自治的系統，在最具經濟價值的工作中表現優於人類。此類系統不包括在與 Microsoft 簽訂的 IP 授權和其他商業條款中，這些條款僅適用於 AGI 先前的技術。

對微軟來說，最令人擔憂的是，OpenAI 的董事會可以隨時決定，在沒有微軟任何投票參與的情況下，他們已經實現了 AGI，而微軟無權獲得用他們的投資創建的 IP。

當你將 OpenAI 與其非營利部門和營利部門相關的[大量治理問題](https://www.nongaap.com/p/p-oppenhaimer-part-1)疊加起來時，微軟必須制定應急計劃。

## **微軟計劃如何減少對 OpenAI 的依賴**

微軟正試圖將其大部分推理量從 OpenAI 的模型轉移到他們直接為其開發 IP 的自己的模型上。這包括 Copilot 和 Bing 計劃，它們推動了微軟人工智慧的發展。當 OpenAI 擁有唯一的模型時，微軟當然會在他們的產品中使用它，但除此之外，他們將優先考慮自己的模型來處理大多數查詢。

問題是如何？

雖然微軟在 AI 人才方面與 OpenAI 甚至與 Meta 都沒有競爭力，但他們正在迅速嘗試盡快培養這些技能。對 Inflection 的偽收購使他們能夠快速跳到一個不錯的模型以及堅實的預訓練和基礎設施團隊，但要實現 OpenAI 不斷變化的目標，還需要做更多的事情。

[

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5f88abbc-c2be-4c3d-8219-b1e46f88770b_1499x931.png)



](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5f88abbc-c2be-4c3d-8219-b1e46f88770b_1499x931.png)

資料來源：SemiAnalysis、OpenAI、Inflection AI

微軟已經擁有一些強大的團隊致力於合成數據，這可以被認為是下一代模型最重要的戰場之一。 Microsoft Phi 模型團隊以大量來自大型模型的合成資料來訓練小型模型而聞名。最新[發布的 Phi-3 模型令人印象深刻。](https://arxiv.org/abs/2404.14219)如果目標只是稍微落後於 OpenAI，那麼這個策略將會奏效。

微軟的另一個團隊 WizardLM 創造了更令人驚訝的東西，稱為「Evol-Instruct」。它是一種基於人工智慧的方法，用於為法學碩士產生大量不同的指令集。目標是提高法學碩士遵循複雜指示的能力，而不依賴於人工創建的數據，這些數據可能昂貴、耗時且缺乏數量/多樣性。

相反，數據是由人工智慧創建和管理的，透過與自身的模擬聊天來遞歸地改進自身。人工智慧將判斷品質並迭代以產生更好的數據。它還利用漸進式學習來改變資料組合，從簡單開始，逐漸增加訓練資料的難度和複雜性，因此模型可以更有效地學習。

Microsoft 目前正在透過 MAI-1 ~500B 參數 MOE 模型進行首次達到 GPT-4 等級的重大努力。它利用 Inflection 預訓練團隊及其資料集與微軟自己的一些合成資料結合。目標是在本月底之前從頭開始擁有自己的內部 GPT-4 級模型。

我們不確定它是否會完全擊中目標，但 MAI-1 計劃只是積極內部建模工作漫長道路的開始。

許多公司透過 Azure 使用 OpenAI 的技術。超過 65% 的財富 500 強企業現在使用 Azure OpenAI 服務。值得注意的是，這並不是直接透過 OpenAI 實現的。如果 Google Deepmind 或 Amazon Anthropic 僅透過微軟推出自己的模式來獲得份額，OpenAI 可能會失去大量業務。

## **分銷和整合是王道嗎？**

隨著 DeepSeek 和 Llama 3 405B 開源，企業沒有理由不託管自己的模型。祖克柏利用開源模式減緩競爭商業採用並吸引更多人才的策略正在創造奇蹟。鑑於 Databricks 在從頭開始訓練優於 GPT 3.5 品質的通用模型方面也非常有能力，因此微調不再是一項艱鉅的任務。

OpenAI 的優勢之一是他們在收集使用資料方面一直處於領先地位，但這種情況很快就會改變。這是因為 Meta 和 Google 都可以更直接地接觸消費者。只有四分之一的美國人曾經嘗試過 ChatGPT，大多數人不會繼續使用它。未來大多數消費者 LLM 使用將透過現有平台、Google、Instagram、WhatsApp、Facebook、iPhone/Android。

雖然 Meta 尚未找到如何將其貨幣化，但他們的 Meta AI 由 Llama 3 70B 提供支持，可在 Facebook、Instagram、Whatsapp 上使用。宣布的推廣已擴展到包括[美國在內的 14 個國家](https://about.fb.com/news/2024/04/meta-ai-assistant-built-with-llama-3/)，這些國家的人口總數為 1.1B。數量驚人的用戶已經可以使用比 ChatGPT 免費模型更好的模型。 Meta AI 正處於其成長曲線的早期階段，僅實現其整個 3.24B 每日活躍用戶群的 1/3。

雖然Llama 3 70B 可能缺乏更大、功能更強的型號的大部分功能，但它可能是適合其用戶的正確產品市場，其中包括許多新興市場的行動中心用戶，人們會假設這種以行動為中心的使用者使用者可能會進行較短的一般知識查詢，而不是集中的高輸入令牌代理用例。 Meta 的部署對 Google 搜尋的傷害可能比 Bing 或 Perplexity 還要大。

為了服務 3B 人群——您顯然需要一個小型且高效的模型來降低推理成本。要么 Meta 已經讓金融數學發揮作用，要么準備投入巨資在消費者人工智慧領域搶佔先機。這兩種情況對現任者來說都意味著災難。

不僅僅是 Meta 正在為戰鬥站集結——谷歌的用戶覆蓋範圍與 Meta 處於同一數量級。如果Google與蘋果達成協議，讓其[Gemini 模型專門在 iPhone 上提供服務](https://www.bloomberg.com/news/articles/2024-03-18/apple-in-talks-to-license-google-gemini-for-iphone-ios-18-generative-ai-tools)，那麼谷歌十多年前用來鞏固其在搜尋市場主導地位的策略也將適用於此。

## **計算和資本為王嗎？**

另一個爭論是計算和資本是否為王。在這種情況下，鑑於[Google 的 TPU 建設步伐異常激進，](https://www.semianalysis.com/p/broadcoms-google-tpu-revenue-explosion)[他們將成為王者](https://www.semianalysis.com/p/google-gemini-eats-the-world-gemini)。諷刺的是，Google現在已經有了重點，並將所有大規模培訓工作集中到一個合併的 Google Deepmind 團隊中，而微軟則開始失去重點，將資源轉移到與 OpenAI 競爭的自己的內部模型上。[](https://www.semianalysis.com/p/broadcoms-google-tpu-revenue-explosion)

> 這裡有一個資本問題。什麼時候開始不再值得投入資金？
> 
> [馬克‧祖克柏](https://www.youtube.com/watch?v=bc6uFV9CJGg&t=24s)

OpenAI 最大的風險之一是資本遊戲才是最重要的。如果是這樣的話，投資最多的科技公司就是贏家。雖然微軟目前的投資最多，但他們並沒有領先 Meta、Google 和 Amazon/Anthropic。 Meta 和谷歌擁有完全的焦點，而亞馬遜和微軟則由於缺乏對其盟友人工智慧實驗室的控製而不得不束手無策。

客製化晶片是另一個要點，因為與購買 Nvidia 晶片相比，它可以大大降低運算成本。[微軟在其雲端部署的客製化人工智慧晶片最少](https://www.semianalysis.com/p/datacenter-model)[，](https://www.semianalysis.com/p/accelerator-model)而且這種情況至少持續到 2026 年。。[](https://www.semianalysis.com/p/accelerator-model)

雖然上面的內容是唱反調的有趣練習，但我們並不相信 OpenAI 注定會失敗，事實上，這一切都只是為了下一代模型而進行的門面裝飾，練習熊市論，我們將在下面簡要討論。