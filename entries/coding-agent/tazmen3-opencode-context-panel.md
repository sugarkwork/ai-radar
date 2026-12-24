---
name: "opencode-context-panel"
genre: "coding-agent"
url: "https://github.com/tazmen3/opencode-context-panel"
repo: "tazmen3/opencode-context-panel"
license: "Apache-2.0"
stars: 5
language: "TypeScript"
created: "2026-12-22"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 272
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、導入後にOpenCodeを再起動し、表示される「Context Panel」の有効化を選ぶ手順です。投稿文の「再起動後に追加される」という説明だけでは有効化手順が抜けています。また、本文で示されたローカルQwenサーバーの接続先は、提供されたREADMEでは確認できません。集計の内訳が正確なのは同じマシン上でllama.cppを使う場合で、それ以外はカテゴリ別内訳が推定値です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135919691008987326"]
fetched_at: "2026-12-24T03:59:17.822120+00:00"
---

# opencode-context-panel

## 出来ること

- OpenCodeのコンテキスト使用量をメッセージ、ツール、システムプロンプト、AGENTS.md、Skills、MCP、残り容量に分けて表示します。圧縮しきい値をコンテキストウィンドウの10〜95%で設定でき、手動圧縮も実行できます。セッション統計や、初回トークン待ち時間、書き込み速度、直近40応答の速度なども表示します。READMEによると、llama.cppを同じマシンで実行する場合は内訳が正確で、それ以外はカテゴリ別の内訳が推定です。

## 目的・背景

- コンテキストを消費している要素を確認し、OpenCodeが自動圧縮するタイミングを選べるようにするプラグインです。READMEでは、しきい値は全セッション・全モデル共通で、OpenCodeのグローバル設定に保存され、コンテキストウィンドウ自体のサイズは変更しないと説明されています。

## 依存関係

- OpenCode Desktop 2.6以降、Git、Node.jsが必要です。投稿ではローカルllama.cppサーバーやQwen向け設定にも触れていますが、提供されたREADMEで確認できる範囲を超える接続先や追加条件は不明です。

## 実行条件

- 作者のREADMEにはUbuntu上のOpenCode 2.6.7でテスト済み、macOSとWindowsは未テストとあります。OpenCodeのインターフェースAPIは実験段階で、OpenCodeの更新によりプラグインが動作しなくなる可能性があるとの説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitでリポジトリを取得し、ディレクトリ内で `node install.mjs` を実行します。OpenCodeを再起動し、「Context Panel」の有効化を選びます。モデル名の横にあるリングから「Details」を開くか、`/context-panel` または `/context-details` を入力します。

## 変更履歴

- 2026-12-24: 初回登録
