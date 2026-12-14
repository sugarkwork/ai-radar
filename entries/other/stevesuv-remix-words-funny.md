---
name: "WordsFunny"
genre: "other"
url: "https://github.com/SteveSuv/remix-words-funny"
repo: "SteveSuv/remix-words-funny"
license: "unknown"
stars: 1770
language: "TypeScript"
created: "2024-12-23"
updated: "2026-10-13"
forks: 228
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 2049
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは投稿でMITと述べられているが、取得したREADMEには記載がなく、API計測でも不明。配布語彙データの出所・利用条件はREADMEから確認できないため、商用利用条件も不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/ruyi3699/status/2121504907786363021"]
fetched_at: "2026-12-14T01:46:31.714251+00:00"
---

# WordsFunny

## 出来ること

- 単語帳を軸に単語一覧と詳細を閲覧でき、詳細には音標、発音、記憶のヒント、释义、短语、例句、同义词、同根词をまとめて表示する。全体検索、単語帳のお気に入り、掌握状態による絞り込みに対応。ログインすると学習進度を記録し、学習カレンダーを確認できる。アカウント、コメント、いいね、テーマ切替、デスクトップ・モバイル表示もREADMEに記載されている。

## 目的・背景

- 単語帳、単語詳細、学習進度、コメント機能を通じた英単語学習サイトとしてREADMEで紹介されている。投稿は教材・試験名で分類した単語帳を挙げ、出版社や試験機関の公式語彙集ではないと説明している。

## 依存関係

- README記載の技術スタックはReact、React Router、Vite、HeroUI、Tailwind CSS、Lucide、oRPC、TanStack Query、Jotai、React Hook Form、Zod、JSON Web Token、Nodemailer、PostgreSQL、Drizzle ORM。

## 実行条件

- READMEの開発手順ではNode.js/npm環境、PostgreSQLデータベース、環境変数の設定が必要。メール登録・パスワード再設定用のEMAIL_SERVER_ADDRESSとEMAIL_SERVER_PASSは任意とされ、既定のSMTPサーバーはsmtp.163.com。語彙データはREADME記載の配布先から取得してインポートする手順だが、配布データの出所・利用条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) `npm install`。2) PostgreSQLデータベースを作成（Docker例は`postgres:16-alpine`）。3) プロジェクト直下の`.env`に`DATABASE_URL`、`JWT_SECRET`、`CRYPTO_SECRET`を設定し、必要ならメール用変数も設定。4) `psql "postgresql://postgres:your_password@localhost:5432/wordsfunny" -f app/.server/db/init.sql`で表を初期化。5) READMEの配布先からデータ圧縮ファイルを取得・展開し、Book、Word、Translation / Phrase / Sentence / Synonym / Cognateの順にインポート。6) `npm run dev`で開発起動。READMEには本番向けに`npm run build`と`npm run start`も記載されている。

## 変更履歴

- 2026-12-14: 初回登録
