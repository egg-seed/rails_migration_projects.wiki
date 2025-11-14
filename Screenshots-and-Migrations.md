# マイグレーション練習ガイド

`rails_migration_demo` を中心に、マイグレーションログや `db/schema.rb` の変化を観察しながら学習するためのチートシートです。Docker Compose で環境を立ち上げたあと、下記のルーチンを回すだけで主要なマイグレーション機能を一通り体験できます。

---

## 1. Railsマイグレーション練習フロー（`rails_migration_demo`）

### 1.1 準備コマンド

```bash
docker-compose build rails_migration_demo
docker-compose up -d postgres rails_migration_demo
docker-compose exec rails_migration_demo bundle exec rails db:prepare

# ログ監視
docker-compose logs -f rails_migration_demo
```

ローカルで直接動かす場合は `cd rails_migration_demo && bundle install && bin/rails db:prepare && bin/rails server -p 3001`。

### 1.2 学習ステップ

| ステップ | マイグレーション例 | 着目ポイント |
| --- | --- | --- |
| 1 | `CreateUsers`, `CreateProducts` | テーブル作成とコメント、デフォルト値の指定 |
| 2 | `AddAgeToUsers`, `AddStockQuantityToProducts` | 既存テーブルのカラム追加 / `null: false` 更新 |
| 3 | `RenameEmailToContactEmail` | `rename_column` とインデックスの追従 |
| 4 | `ChangePriceToFloatInProducts` | `reversible` ブロックでの型変更 |
| 5 | `AddStatusToProducts` | enum用整数カラムと既定値の扱い |
| 6 | `AddUuidToProducts` | `enable_extension 'pgcrypto'` と UUID 追加 |
| 7 | `MigrateUserDataExample` | `up`/`down` を分けたデータ移行 |

各ステップで以下をルーチン化すると学習効果が高まります。

1. `docker-compose exec rails_migration_demo bin/rails db:migrate` を実行しログを確認
2. `docker-compose exec rails_migration_demo bin/rails db:schema:dump` でスキーマ差分を取得
3. 画面 (`http://localhost:3001`) の一覧を更新し、UIに反映される項目があればスクリーンショットへ反映
4. 必要に応じて `bin/rails db:rollback STEP=1` で巻き戻し、挙動を比較

### 1.3 補助コマンド

```bash
# 状態確認
docker-compose exec rails_migration_demo bin/rails db:migrate:status

# スキーマ／シード
docker-compose exec rails_migration_demo bin/rails db:schema:dump
docker-compose exec rails_migration_demo bin/rails db:seed

# 追加マイグレーション作成
docker-compose exec rails_migration_demo bin/rails g migration AddFooBar baz:string
```

---

## 2. よくあるトラブルと対処

- **PostgreSQLに接続できない**: `docker-compose ps` で `postgres` サービスが起動しているか確認し、`.env` のポート競合がないかを見直す。
- **マイグレーションが行き詰まる**: `bin/rails db:migrate:status` で `down` の項目を特定し、`STEP` を指定してロールバック。
- **画面キャプチャが旧状態のまま**: `public/*.png` を更新後に `git status` で差分を確認し、ブラウザキャッシュをクリア（ハードリロード）して反映を検証。
- **構造.sql デモでエラー**: `rails_schema_demo_structure` では PostgreSQL 固有機能を使うため、必ず PostgreSQL 16 を使用し `rails db:structure:load` を実行する。

---

## 3. 追加リソース

- `rails_migration_demo/README.md`: 本ページの詳細版。スクリーンショットもここから参照。
- `rails_column_types_demo/MIGRATION_EXAMPLES.md`: PostgreSQL固有型のマイグレーション実例集。演習を拡張したい時に利用。
- `rails_schema_demo` / `rails_schema_demo_structure` README: `schema.rb` と `structure.sql` の違いをUI付きで確認する資料。

必要に応じてこのページを起点に、個々のマイグレーションの解説やキャプチャコレクションページへリンクを増やしてください。
