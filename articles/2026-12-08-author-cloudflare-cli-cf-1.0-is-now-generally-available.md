---
name: "Cloudflare CLI (cf) 1.0 is now generally available"
genre: "coding-agent"
url: "https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "記載された手順・機能は公式資料上の情報で、独立した実機検証は未実施。実用性・再現性も未確認。認証条件は操作ごとに確認が必要で、公式記事は全API操作のログイン・認証要件を明記していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Feljoy_ix/status/2131114168296309114"]
fetched_at: "2026-12-27T23:34:46.902164+00:00"
---

# Cloudflare CLI (cf) 1.0 is now generally available

## テーマ

- Cloudflare CLI（cf）1.0の一般提供開始と、Cloudflare Workersの初期化、開発、ビルド、デプロイ、既存Wranglerプロジェクトの移行手順。

## 著者の主張

- Cloudflareはcfを新規・既存の全Cloudflareプロジェクトで推奨するデフォルトCLIと説明し、Cloudflare APIスキーマから生成された2,900超のコマンド、構造化JSON出力、コマンドのdry-run対応を挙げている。また、coding agentからの利用、Vite連携、型付き設定、Wranglerからの移行などを説明している。これらはCloudflareによる機能説明で、独立実測ではない。

## 裏取り・注意点

- 公式記事にはnpm・yarn・pnpmによるインストール、`cf cli search`・`cf schema`・`cf docs search`の例、`cf init`から`cf dev`までの流れ、`cf build`後の`cf deploy --prebuilt --dry-run`、Wrangler移行前の`cf migrate --dry-run`が掲載されている。ローカルのコマンド検索はログイン不要と明記されているが、全API操作を認証なしで使えるとは確認できない。記事内のVite等の性能・利点の説明はCloudflareの記述として扱う。実機での動作、実用性、再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式変更履歴「Cloudflare CLI (cf) 1.0 is now generally available」。2026-12-08公開。https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/

## 変更履歴

- 2026-12-27: 初回登録
