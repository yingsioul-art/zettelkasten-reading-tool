# 引導式論文閱讀工具（卡片盒筆記法）

針對師資培訓回饋（feedback faculty development）文獻的互動式閱讀工具，採五階段引導式流程，協助讀者用卡片盒筆記法（Zettelkasten）從論文中萃取永久卡。

## 包含論文（共 33 篇）

| 設計類型 | 篇數 | 說明 |
|---|---|---|
| RCT | 2 | bajwa2020, holdsworth2016 |
| Quasi-experimental (Q_) | 13 | blomberg, dekker, eckstrom, junod 2013/2014a/2014b, knott, minouei, oikarainen, renting2023, unterman, wilbur, beza |
| 單組前後測 | 16 | alevi, berbano, buyck, jan, **🌟 Lüchinger 2023**, macedo, mccutcheon, mookherjee, paige, preston, rivkin, roberts, salerno 2002/2003, sturpe, walsh, woda |
| 單組後測（實為 retrospective）| 1 | **⚠️ schlair 2017** |
| 獨立樣本前後 | 1 | stone 2003 |

## 五階段流程

1. **讀文章**：8 段（Abstract → Limitations）逐段閱讀，按 6 個反應按鈕（皺眉 / 眼睛一亮 / 不相信 / 預期落空 / 想到自己 / 想反駁）標記
2. **整理反應**：勾選哪些反應值得升級為「種子」
3. **提煉種子**：把原始反應重寫成一句精煉的種子陳述
4. **Luhmann 三檢驗**：原子性 / 自足性 / 反事實 三題篩選
5. **寫永久卡**：通過篩選的種子寫成永久卡（標題 + 主張 + 為什麼重要），一鍵匯出 Markdown

## 使用方式

1. 開啟 `index.html`（瀏覽器或 GitHub Pages URL）
2. 從頂部下拉選單選擇要讀的論文
3. 進度自動存在瀏覽器 localStorage（換瀏覽器或清除快取會重置）
4. 完成後從第 5 階段匯出 Markdown 貼到 Obsidian

## 本地開啟

直接雙擊 `index.html` 即可（純前端，無需後端）。

## GitHub Pages 部署

啟用 GitHub Pages 後，網址格式為：
`https://<your-username>.github.io/<repo-name>/`

例：`https://yingsioul-art.github.io/zettelkasten-reading-tool/`

## 技術細節

- 純 HTML + CSS + JavaScript，無外部依賴
- localStorage 儲存進度（每篇論文獨立 key）
- 中文支援（PingFang TC、Microsoft JhengHei）
- 約 81KB，單檔可離線使用

## 緊湊版說明

為了控制檔案大小，前 2 篇 RCT（bajwa, holdsworth）保留較完整 sections，其餘 31 篇用緊湊格式（每篇 1 個壓縮 section + 完整 claudeSeeds + templateExample）。**完整 v2 評讀內容**請參考 vault：
`D:\Zettelkasten\ZK\02_Literature Notes\評讀\v2_新框架\`

## 重要校正待處理

- **renting2023**：✅ 主文已補（2026-05-01）—— quasi-experimental controlled，n=181→107（41% 流失），主結果 F(1,87)=6.76, p=0.04 邊界
- **schlair2017**：filename 標「單組後測」實際是 retrospective pre-post
- **schlair2017**：vault 中「6 維度 feedback model」引用是錯的，實際 10 維度

## 累積 47 條閱讀篩選器

從 33 篇 v2 評讀累積出可重複使用的判讀工具，主題涵蓋：設計層次、測量/工具層次、統計/Reporting 層次、結論/修辭層次、Selection/介入污染層次。
