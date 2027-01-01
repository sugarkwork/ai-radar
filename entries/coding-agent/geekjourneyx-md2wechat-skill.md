---
name: "md2wechat"
genre: "coding-agent"
url: "https://github.com/geekjourneyx/md2wechat-skill"
repo: "geekjourneyx/md2wechat-skill"
license: "unknown"
stars: 3887
language: "Go"
created: "2026-01-11"
updated: "2026-12-25"
forks: 429
open_issues: 5
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 17
size_kb: 141966
archived: false
flags: ["unverified"]
risk_notes: "ライセンス欄はGitHub APIでunknownです。READMEのバッジは「Source Available」としていますが、利用条件の詳細はこの資料から確認できません。変換などのAPIモードは有料で、API Keyが必要とREADMEに記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2138270129632735388"]
fetched_at: "2027-01-01T02:59:53.706890+00:00"
---

# md2wechat

## 出来ること

- READMEによると、Markdownから微信向けHTMLへの変換、公開前の検査、テーマとレイアウトの確認、カバー画像・インフォグラフィック生成、微信草稿作成などをCLIから行えます。Agent向けに `capabilities`、`doctor`、`inspect` などのJSON出力コマンドも用意されています。APIモードの変換・プレビューは有料APIを利用し、草稿作成は `convert --draft` を明示して実行する手順です。

## 目的・背景

- READMEでは、公众号の執筆・整形・公開準備を検査可能なCLIコマンドに分け、Agentが現在の機能や草稿作成条件をJSONで確認できるようにするツールとして説明されています。

## 依存関係

- READMEのクイックスタートは npm によるCLIインストールを案内しています。APIモードを使う場合はmd2wechat API Keyが必要です。ほかの必須依存関係はREADMEの提示範囲から確認できません。

## 実行条件

- READMEはGo 1.26.1+のバッジを掲載し、npmから `@geekjourneyx/md2wechat@3.10.0` をインストールする手順を示しています。API変換には有料API Keyが必要です。草稿作成は微信連携設定を済ませたうえで、`inspect --draft` で確認し、明示的に `convert --draft` を実行する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`npm install -g @geekjourneyx/md2wechat@3.10.0`、`md2wechat version --json`、`md2wechat config init --json`、`md2wechat config validate --json`。API Keyを設定した後、`md2wechat inspect article.md --json` と `md2wechat preview article.md --output preview.html` で確認・プレビューできます。草稿作成が必要な場合は、先に `md2wechat inspect article.md --draft --cover cover.jpg --json` を実行し、条件を確認してから `md2wechat convert article.md --draft --cover cover.jpg` を実行します。

## 変更履歴

- 2027-01-01: 初回登録
