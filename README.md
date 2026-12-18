# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627042]
* **姓名**：[鄭軍]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：Windows CUDA 12.8

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。
### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [x] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
  - [x] 1-A
  - [x] 1-B
  - [x] 1-C
- [x] **結構健全度 (Mechanical Sanity)**：
  - [x] 拓撲錨定率
  - [x] 運用「中位數 (Median)」計算文本長度。
- [x] **語意品質 (Semantic Quality)**：
  - [x] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [x] **觀測儀表板與報告**：
  - [x] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
  - [x] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。
### Week 10：下課前檢查清單

- [x] 所有 7 個 `TODO` 檢查都通過，notebook **保留輸出**並存檔
- [x] 反思 3 題已作答
- [x] `week10_retrieval_comparison.json` 已產生
- [x] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [x] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [x] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [x] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳

### Week 12: Chunking Strategies & Vector Index

- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略
  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 | 0.75 | 0.79 |
  | B 固定長度+重疊 | 0.67 | 0.83 |
  | C 依條文(無標題) | 0.67 | 0.83 |
  | D 依條文+標題 | 0.71 | 0.88 |
  | D 依條文+標題 800 | 0.75 | 0.92 |
- [x] **自己出題**：2 題，看 A、B、D 的排名
- [x] (選做) 改一個設定再比較一次（MAX_CHARS = 800，hit@5 提升至 0.92）

### Week 14: RAG Pipeline
- [x] **檢索 R**：retrieve，用第 12 週的索引（策略 D）取前 5 名
- [x] **組合提示 A**：build_prompt，只送中文 embed_text
- [x] **生成 G**：Groq openai/gpt-oss-120b，引用條號、找不到就說找不到
- [x] **11 題測試**：答對 6 / 8，校規沒有時說找不到 3 / 3
- [x] **自己出 3 題並親自查證**
- [x] （自學，12/27 前）Streamlit 網頁介面 `app/app.py`（已加入姓名學號、3 個範例問題按鈕、Top-K 調整滑桿與對話紀錄，並附截圖 `app/screenshot.png`）

#### Streamlit 網頁介面執行方式
1. 確認已完成第 12 週切塊資料（`data/processed_v2/`）、向量索引與根目錄 `.env`（含 `GROQ_API_KEY`）。
2. 啟用虛擬環境並安裝依賴（已列於 `requirements.txt`）：
   ```bash
   source .venv/Scripts/activate
   python -m pip install -r requirements.txt
   ```
3. 於專案根目錄啟動網頁介面：
   ```bash
   python -m streamlit run app/app.py
   ```
   （若環境允許直接執行執行檔，亦可使用 `streamlit run app/app.py`）

### Week 15: 期末技術挑戰報告 (Final Report)
- [x] 產生個人化題目與驗證碼（`notebooks/15_final_questions.ipynb`、`week15_final_questions.json`）
- [x] 完成期末技術挑戰報告（`FINAL_REPORT.md`，含 A/D 切塊比較、雙題實測與 `find()` 查證、重複提問與 `k=8` 實驗、提示詞注入測試）
- [x] 更新 AI 協作紀錄（`AI_USAGE.md` Week 15）
