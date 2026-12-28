# 國小國語・自然・社會｜Padlet 經典遊戲 Prompt 產生器

![Padlet Prompt Generator](https://img.shields.io/badge/教學工具-Padlet%20互動遊戲-indigo)
![HTML5](https://img.shields.io/badge/Tech-HTML5%20%2B%20Tailwind%20CSS-blue)
![License](https://img.shields.io/badge/License-MIT-green)

專為國小教師設計的 **Padlet 經典遊戲閱讀理解 Prompt 產生器**。只要選擇科目、年段並貼上課文或單元重點，即可一鍵組裝高品質的 AI Prompt（適用於 ChatGPT / Gemini），快速產出可直接貼上 Padlet 開局的互動遊戲內容！

## ✨ 功能特色

- **三大科目專屬模板**：內建**國語科**、**自然科**、**社會科**三種教學情境與配色。
- **動態遊戲模式選擇**：
  - 國語科：九宮格賓果、記憶配對卡、劇情偵探尋寶
  - 自然科：科學闖關大挑戰、實驗步驟接龍、迷思概念是非擂台
  - 社會科：時空偵探任務卡、地理尋寶線索卡
- **一鍵帶入範例**：快速預覽各科 Prompt 產出效果。
- **即時組裝與一鍵複製**：右側即時預覽並計算字數，點擊即可複製至剪貼簿。
- **Padlet 版面設定對照表**：內建各類經典遊戲對應的 Padlet 版面與必開設定指南。
- **免架設、零依賴**：單一 `index.html` 檔案，直接使用 Tailwind CSS 與 Lucide Icons CDN，完美支援手機與電腦瀏覽。

## 🚀 快速部署到 GitHub Pages

1. 將本專案的 `index.html` 與 `README.md` 上傳至您的 GitHub Repository。
2. 進入 Repository 的 **Settings** > **Pages**。
3. 在 **Build and deployment** 的 **Source** 選擇 `Deploy from a branch`。
4. **Branch** 選擇 `main` 並選擇 `/ (root)` 資料夾，點擊 **Save**。
5. 約 1 分鐘後即可透過 `https://<您的帳號>.github.io/<Repository名稱>/` 分享給其他老師使用！

## 📁 檔案結構

```text
.
├── index.html   # 主程式（包含介面、樣式與 Prompt 產生邏輯）
└── README.md    # GitHub 專案說明文件
```

## 📄 授權條款

本專案採用 [MIT License](https://opensource.org/licenses/MIT) 授權，歡迎國小教師自由修改、分享與運用於教學現場。