# 台灣長照資源與需求分析：數據驅動與 AI 洞察

## 專案簡介
本專案旨在透過數據分析、統計建模與生成式 AI (GenAI) 技術，深入探討台灣長期照顧（長照）服務的資源佈建現況、服務需求趨勢及潛在的區域差異。我們利用公開數據，提供決策者清晰的洞察與具體的政策建議。

## 專案目標
*   **數據整合與清洗**：處理來自不同來源的長照相關數據。
*   **資源現況分析**：評估各縣市 A、B、C 級長照資源的佈建達成率與分佈狀況。
*   **服務需求探討**：分析服務對象的人口學特性及申報服務的季節性趨勢。
*   **供需關聯性驗證**：探討資源佈建與服務使用量之間的關係。
*   **未來趨勢預測**：建立模型預測未來申報金額。
*   **GenAI 應用**：建構一個智慧助理 (Pandas Agent)，透過自然語言查詢數據並獲得即時洞察。

## 專案依賴套件 (requirements.txt)
若要在其他環境執行此專案，請確保安裝以下套件：

```text
pandas
numpy
matplotlib
seaborn
openpyxl
python-dotenv
mistralai
langchain
langchain-community
langchain-mistralai
langchain-experimental
```

## 環境設置
1.  **Google Drive 掛載**：
    ```python
    from google.colab import drive
    drive.mount('/content/drive')
    ```
2.  **API Key 設定**：
    將 Mistral AI 的 API Key 儲存於 Google Drive 路徑 `/content/drive/MyDrive/Credentials/.env` 中的 `.env` 檔案內，變數名稱為 `MISTRAL_API_KEY`。
    ```python
    from dotenv import load_dotenv
    import os
    env_path = '/content/drive/MyDrive/Credentials/.env'
    load_dotenv(env_path)
    api_key = os.getenv('MISTRAL_API_KEY')
    ```
3.  **中文字體安裝**：
    ```bash
    !apt-get install -y fonts-noto-cjk
    ```
    並配置 `matplotlib` 以支援中文字體顯示。

## 使用數據
本專案使用以下公開數據：
*   **各縣市長照資源布建情形**：`df_res` (A/B/C 級點位的目標、實際數及達成率)。
*   **各縣市服務費用申報情形**：`df_master` (114 年各月份、各縣市的申報件數與金額)。
*   **長期照顧服務使用者人口學特性**：`df_demo_rich` (110-113 年服務對象性別與年齡層)。

## 核心發現與分析師觀點
1.  **供需高度關聯性**：
    *   B 級單位（居家服務等）的佈建數與縣市申報總金額呈現 **0.985 的極高度正相關**，顯示服務據點普及直接帶動服務使用率。建議針對申報額較低的縣市，優先評估 B 級單位的覆蓋率。
2.  **區域資源佈建不均 (城鄉差距)**：
    *   **連江縣**在 A、B、C 三級資源的達成率均顯著偏低，甚至 A 級達成率為 0，顯示離島地區面臨嚴重的長照服務斷鏈風險。
    *   六都與非六都或離島縣市在資源配置上有極大的不對稱性。
3.  **未來需求預測 (115年 Q1)**：
    *   利用線性回歸模型（含季節特徵）預估，115 年第一季全台月均申報金額將維持在 **42 億至 45 億千元** 之間，且呈現穩定增長趨勢。
    *   隨著 65 歲以上人口（佔服務對象 88.9%）持續增加，預算編列需考慮每年約 10-15% 的成長空間。
4.  **GenAI 技術整合優勢**：
    *   透過 LangChain 與 Mistral AI 建立的 Pandas Agent，能讓決策者透過自然語言直接詢問複雜的跨表關聯問題，大幅降低了數據分析的技術門檻。
    *   Agent 能自動辨識數據中的異常點（如達成率極低之縣市）並給予具體的分析建議。

## 專案結構
*   `*.ipynb`：包含數據清洗、分析、視覺化、統計建模及 GenAI 應用程式碼。
*   `data/`：原始數據檔案。
*   `.env`：API 金鑰等環境變數配置 (建議不在版本控制中)。

## 如何運行
1.  將 `.ipynb` 文件下載至您的 Colab 環境或 Jupyter Notebook。
2.  依照上述「環境設置」步驟準備好您的運行環境。
3.  依序執行 Notebook 中的所有 Cell 即可重現所有分析與結果。

## 資料來源
[衛生福利部-長期照顧服務統計](https://1966.gov.tw/LTC/lp-6485-207-1-20.html)
