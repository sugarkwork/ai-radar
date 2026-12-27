---
name: "Firmópolis"
genre: "coding-agent"
url: "https://github.com/HelbertMoura/escritorio-agentes"
repo: "HelbertMoura/escritorio-agentes"
license: "AGPL-3.0"
stars: 29
language: "JavaScript"
created: "2026-11-04"
updated: "2026-12-26"
forks: 4
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 159160
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125070409204994313"]
fetched_at: "2026-12-27T21:10:17.694979+00:00"
---

# Firmópolis

## 出来ること

- agentes.chatのワークスペースを、エージェントが机で働いたり、承認待ちになったりするピクセルアートのオフィスとして表示する。オプションのローカルブリッジを使うと、Claude Code、Codex、agy、OpenCode、MiniMax、Maestriなど、このPC上の端末状態も表示できる。READMEは、マップの閲覧ではAIモデルを呼び出さずトークンも消費しないと説明している。

## 目的・背景

- エージェントを運用するチームや企業向けに、壁面画面、サブモニター、スマートフォンでチームの状態を一覧できるセルフホスト型ページとして案内されている。会社ごとに自分のコピーを設置してブランドを設定できる。

## 依存関係

- READMEの記載では、フロントエンドはビルド工程なしのバニラJavaScriptとcanvas。Python 3.10以上で標準ライブラリのみを使う。

## 実行条件

- READMEのクイックスタートでは、架空データのローカルツアーをアカウントなしで試せる。agentes.chatに接続する場合は、自分で設置したページから接続先を選び、読み取りアクセスのみを許可して最初の読み取り結果を元のワークスペースと照合する。返信モードは初期状態でオフにする手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのローカルツアーを開き、架空データで表示を確認する。2. 自分の設置環境で「Connect to agentes.chat」を選び、読み取りアクセスを許可してエージェントと状態を照合する。3. 端末上の状態も表示する場合はREADMEのローカルブリッジ手順を参照する。ブリッジの変更適用前には `ponte setup --plano` でプレビューするよう案内されている。

## 変更履歴

- 2026-12-27: 初回登録
