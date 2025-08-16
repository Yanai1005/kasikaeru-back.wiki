# ローカル
本番環境の`--remote`を外せば、作成可能

# 本番環境
テーブル確認
```
npx wrangler d1 execute kasikaeru --remote --command="SELECT name FROM sqlite_master WHERE type='table';"
```
スキーマを適用
```
npx wrangler d1 execute kasikaeru --remote --file=./schema.sql
```
データをクリア
```
npx wrangler d1 execute kasikaeru --remote --command="DELETE FROM lent_records;"
npx wrangler d1 execute kasikaeru --remote --command="DELETE FROM objects;"
npx wrangler d1 execute kasikaeru --remote --command="DELETE FROM users;"
npx wrangler d1 execute kasikaeru --remote --command="DELETE FROM categories;"
```
新しいデータを投入
```
npx wrangler d1 execute kasikaeru --remote --file=./sample-data.sql
```