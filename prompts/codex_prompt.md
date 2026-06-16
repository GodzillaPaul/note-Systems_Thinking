# 給 Codex 的指令

你現在要協助我建立一個「吳兆田系統思考 × AI 管理者分身」的主管訓練網頁。

請讀取以下資料：

- `data/knowledge_base.json`
- `data/course_segments.json`
- `data/webpage_plan.json`
- `notes/00_master_notes.md`
- `notes/03_codex_build_spec.md`
- `web/thinking_systems_clean.html` 作為視覺風格參考

## 目標

請建立一個新的單頁式網頁：

`index.html`

這個網頁不是逐字稿，也不是複製貼上筆記，而是要讓主管一眼理解：

1. AI 不是工讀生，而是管理者分身
2. 人會從事實跳到腦補，再跳到行動
3. System 1 快腦會快速反應，System 2 慢腦要負責檢查
4. 後設認知是管理自己思考的暫停鍵
5. 出事不是找戰犯，而是改流程
6. 團隊不是各司其職，而是能互相補位
7. P = H × D - I 是主管改善績效的操作公式
8. 問題描述必須是目標與現況的落差

## 設計要求

- 介面要像主管訓練簡報，不要像文章。
- 一屏一重點，大字、少字、強視覺動線。
- 保留滾動動畫，但不要影響閱讀。
- 手機版要能正常閱讀。
- 使用 CSS 變數管理色彩。
- 不要使用 emoji 當主視覺。
- 不要直接搬逐字稿。

## 產出

請建立：

- `index.html`
- `assets/` 若有需要
- `README.md` 更新使用方式

完成後請說明：

1. 做了哪些章節
2. 哪些資料來自 knowledge_base
3. 下一步可以怎麼擴充第三段、第四段逐字稿
