# 個人簡歷網站 (Single Page Portfolio)

本專案為前端開發與 Git/GitHub 版本控制實作作業，使用 HTML5 與 CSS3 打造響應式個人簡歷網頁。

## 版本回復說明 (git revert)
我在這次作業中使用 `git revert` 回復某個 commit（`style: test bright pink background color`），原因是先前在測試網頁背景色時誤用了過於刺眼的亮粉色，影響整體閱讀體驗，因此透過 `git revert` 安全地將樣式還原為原本的淺灰底色，同時保留完整的版本修改紀錄。

## A/B 版本實驗說明
針對「專業技能」區塊，我分別建立了兩個分支進行 A/B 測試：
- **版本 A (`feature/skills-bars`)**：進度條版
- **版本 B (`feature/skills-tags`)**：標籤雲版

**採用與未採用原因**：最終我選擇合併 **版本 B（標籤雲版）** 至 `main` 分支，並保留版本 A 的 PR 不予合併。原因是標籤雲能更簡潔地呈現跨領域（程式設計、醫學資訊、社團溝通）的多元技能，且在手機版窄螢幕下具備更好的自動換行排版彈性；而版本 A 的百分比數值較為主觀，故未採用。