---
name: "Second Brain"
genre: "rag"
url: "https://github.com/FieldHacker/Second-brain-public"
repo: "FieldHacker/Second-brain-public"
license: "unknown"
stars: 2
language: "JavaScript"
created: "2026-12-29"
updated: "2026-12-30"
forks: 1
open_issues: 3
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 16373
archived: false
flags: ["unverified"]
risk_notes: "READMEでライセンスが確認できず、測定情報もunknownです。利用・再配布条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138480841609376079"]
fetched_at: "2026-12-31T09:39:47.737799+00:00"
---

# Second Brain

## 出来ること

- Markdownノートのフォルダを読み込み、銀河状の3D表示を備えた単一HTMLファイルを生成します。ノート間のリンク、タグ、フォルダなどを表示に使えます。Ollama上の埋め込みモデルを使った類似ノート検索用データや、単語と意味による検索用データも生成できます。ChatGPTのデータエクスポートをMarkdownノートに変換する機能もあります。

## 目的・背景

- 個人のノートを、関連するノートやセクションへ移動できる視覚的な閲覧画面として扱うプロジェクトです。READMEでは、生成HTMLを直接開く場合はオフラインで動作し、ノートフォルダを読み取ると説明しています。

## 依存関係

- README記載のサンプル生成にはNode.js 18以降が必要です。意味による類似検索・検索データの作成では、ローカルのOllamaと埋め込みモデルを使用します。`scripts/embed.mjs`の既定モデルは`nomic-embed-text`です。

## 実行条件

- READMEではChromeまたはEdgeで生成HTMLを開く手順を案内しています。Windowsは`Build My Brain (Windows).bat`、Mac/Linuxは`sh build-my-brain.sh`、または任意のシステムでNode.jsのビルドスクリプトを実行します。直接開いたHTMLはオフラインでネットワーク要求を行わないと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18以降を用意し、リポジトリのルートで`npm ci --omit=dev --ignore-scripts`、続けて`npm run sample`を実行します。生成された`dist/second-brain-sample.html`をChromeまたはEdgeで開きます。自分のノートから作る場合は`node scripts/build-brain.mjs "ノートフォルダのパス" --open`を実行します。

## 変更履歴

- 2026-12-31: 初回登録
