# PulseFlow Yoga｜Vincent 老師瑜伽約課系統

## 檔案說明
- `index.html`：前端跨平台網頁主程式（已內嵌 `@supabase/supabase-js` CDN 與教室封面圖片）。
- `supabase/schema.sql`：Supabase PostgreSQL 完整建表、RLS 權限、交易函式（RPC）與 `pg_cron` 效期排程腳本。

## 上傳至 GitHub 與部署步驟
1. 解壓縮本檔案，將 `index.html`、`README.md` 與 `supabase` 資料夾拖曳上傳至你的 GitHub 儲存庫。
2. 登入 [Supabase](https://supabase.com/dashboard/sign-in)，在 **SQL Editor** 執行 `supabase/schema.sql`。
3. 登入 [Vercel](https://vercel.com/) 匯入該 GitHub 儲存庫，點擊 **Deploy** 即可取得正式網址。
