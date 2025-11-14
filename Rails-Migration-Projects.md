# Rails Migration Projects ガイド

Rails 8系とPostgreSQL 16を前提に、複数の学習用Railsアプリを1つのDocker Compose環境へまとめたプロジェクトの概要と運用ポイントを整理します。`rails_migration_demo`、`rails_schema_demo`、`rails_schema_demo_structure`は同一のPostgreSQLノードとネットワークを共有し、Rails 8の新機能を通してデータベース運用のベストプラクティスを学べます。

---

## 1. プロジェクト全体像

- **目的**: Rails 8移行とPostgreSQL化の知見を1セットの教材に集約
- **共通基盤**: Docker Compose + PostgreSQL 16 + Ruby 3.3
- **特徴的な機能**: Propshaftアセット、Solid Cache/Queue/CableによるDBベースのキャッシュ・ジョブ・Action Cable

### 各アプリの役割

| アプリ | ポート | 目的 | 備考 |
| --- | --- | --- | --- |
| `rails_migration_demo` | 3001 | マイグレーション実践 | Rails 8.0.2、PostgreSQL対応済み |
| `rails_schema_demo` | 3002 | スキーマ管理実践 | Rails 7.1.5 → 8.0.2へアップグレード |
| `rails_schema_demo_structure` | 3003 | スキーマ構造分析 | Rails 7.1.5 → 8.0.2へアップグレード |
| PostgreSQL | 5432 | 共通DBサーバー | 外部接続も可 (`localhost:5432`) |

---

## 2. ディレクトリ構造

```
rails_migration_projects/
├── docker-compose.yml        # 4サービス(3 Rails + PostgreSQL)を定義
├── .env                      # 共有環境変数
├── init-postgres.sql         # DB作成と権限付与
├── Makefile / Makefile.column_types
├── README.md                 # 運用ガイド
├── rails_migration_demo/
├── rails_schema_demo/
└── rails_schema_demo_structure/
```

各Railsアプリ配下には以下が共通で含まれます。

- `Dockerfile.dev`: Ruby 3.3ベースの開発コンテナ
- `Gemfile`: Rails 8・PostgreSQL向け依存関係（`pg`, `solid_*`, `brakeman`, `rubocop-rails-omakase`等）
- `config/database.yml`: `.env`から読み込むPostgreSQL接続設定

---

## 3. 共通インフラと設定

### Docker Compose
- 全サービスが`rails_network`で疎通
- Railsサービスはボリュームマウントによりホットリロード可能
- Postgresコンテナは外部公開（`localhost:5432`）

### PostgreSQL初期化
- `init-postgres.sql`でアプリごとのデータベース作成
- ユーザー / パスワード / DB名は `.env` で管理

### 環境変数（.env）

| 変数 | 役割 |
| --- | --- |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT` | 共通PostgreSQL設定 |
| `MIGRATION_DEMO_DB`, `SCHEMA_DEMO_DB`, `SCHEMA_STRUCTURE_DB` | アプリごとのデータベース名 |
| `MIGRATION_DEMO_PORT`, `SCHEMA_DEMO_PORT`, `SCHEMA_STRUCTURE_PORT` | Railsサービスの公開ポート |

---

## 4. Rails 8対応での主な改善点

1. **Rails 8.0.2 / Ruby 3.3への統一**
2. **PostgreSQLアダプター (`pg`) と環境変数駆動の `database.yml`**
3. **Propshaft導入でモダンなアセットパイプライン**
4. **Solid Cache / Solid Queue / Solid Cable によるDBベースのキャッシュ・ジョブ・Action Cable**
5. **セキュリティ/品質ツール**: `brakeman`, `rubocop-rails-omakase`

---

## 5. セットアップと起動手順

1. 依存環境（Docker, Docker Compose, make）をインストール
2. `.env` をコピー・編集して環境変数を設定
3. 初回ビルドと起動
   ```bash
   make build
   make up
   ```
4. 個別サービスのみを動かす場合
   ```bash
   make postgres
   make migration
   make schema
   make structure
   ```

Railsにアクセスする際は `http://localhost:<ポート>`、PostgreSQLへは下記で接続します。

```bash
psql -h localhost -p 5432 -U rails_user -d migration_demo_development
```

---

## 6. 運用コマンドとログ確認

| コマンド | 説明 |
| --- | --- |
| `make status` | コンテナ稼働状況を確認 |
| `make logs` / `make logs-postgres` | 全サービス or Postgresのログを追跡 |
| `make restart` | 全コンテナを再起動 |
| `make down` | コンテナ停止（データは残る） |
| `make clean` | ボリューム含め完全削除後に再構築 |

---

## 7. トラブルシューティング

### Docker周り
- iptablesエラーが出る場合: `sudo systemctl restart docker`
- ネットワーク不調: `docker network prune -f`
- ボリューム破損: `docker volume prune -f`

### Rails / Bundler
- Bundlerの不整合: 該当サービスを再ビルド
- DB接続できない: Postgresコンテナとポート競合を再確認
- ポート競合: `.env` のポート番号を調整

### フルリセット
```bash
make clean
make build
make up
```

---

## 8. 今後の拡張アイデア

1. **監視・可視化**: Prometheus/Grafana、集中ログ収集
2. **CI/CD**: GitHub Actionsでテスト〜デプロイ自動化
3. **セキュリティ**: Secrets管理、脆弱性スキャン
4. **本番適用**: 本番用Dockerfile・ネットワーク・TLS設定の強化

