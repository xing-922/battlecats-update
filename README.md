# 貓咪大戰爭更新統整

《貓咪大戰爭》日版／台版更新統整：新貓、聯組、敵人、轉蛋與關卡。

- **網站**：https://xing-922.github.io/battlecats-update/
- **開發者主頁**：https://xing-922.github.io/

## 資料怎麼來

- **官方網站資料**
  - PONOS 官網新關卡頁、新敵人與能力圖示、新角禮包圖、App Store 版本號
  - 由 GitHub Actions 每 5 分鐘自動抓取，存在 `data.json`，不要手改
- **拆包資料**
  - 新版 APK 拆包比對：新貓、三階／四階、本能／超本能、數值變更、聯組、敵人、轉蛋與關卡
  - 存在 `unpack.json`、`cats.json`、`update-extra.json` 等檔案，自動抓取不會覆蓋
  - 查不到或官方沒寫的資料不推導成確定內容

版本頁依地區（日版／台版）與遊戲版本分開，路徑如 `/jp/161000`、`/tw/160000`。

## 這個倉庫放什麼

- `index.html`：網站本體，讀同目錄的 JSON 資料顯示
- `data.json`：官方網站自動抓取的資料
- `unpack.json`、`cats.json`、`update-extra.json`、`version-*.json`：拆包整理資料
- `scripts/fetch.py`：官方資料抓取程式
- `.github/workflows/update.yml`：每 5 分鐘自動抓取並更新
- `AUTOMATION.md`：自動化流程說明

非官方網站，與 PONOS 無關。
