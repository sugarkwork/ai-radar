---
name: "reg-suit"
genre: "eval"
url: "https://github.com/reg-viz/reg-suit"
repo: "reg-viz/reg-suit"
stars: 1315
forks: 113
open_issues: 73
size_kb: 15403
language: "TypeScript"
created: "2017-06-26"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/naka_1717/status/2132770141217894790"]
fetched_at: "2026-12-26T12:14:07.367452+00:00"
---

# reg-suit

## 出来ること

- 現在の画像と以前の画像を比較し、差分のHTMLレポートを作成するCLI。プラグインを使ってスナップショットを外部ストレージへ保存し、比較結果を通知できる。

## 目的・背景

- スナップショットテストに着想を得た視覚的回帰テスト用ツール。画像を入力して比較する仕組みとして説明されている。

## 依存関係

- CLI本体の導入はnpmを使用。外部ストレージや通知などの機能はプラグインに依存し、READMEにはS3、Google Cloud Storage、GitHub、GitLab、Slackなどのプラグインが記載されている。

## 実行条件

- README記載の導入手順は `npm install -g reg-suit`。プロジェクト内で `reg-suit init` を実行して設定し、`reg-suit run` で実行する。比較対象画像を含む `actualDir` の設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g reg-suit`
2. 対象プロジェクトへ移動して `reg-suit init` を実行し、質問に回答する。
3. `reg-suit run` を実行する。

READMEの設定例では `regconfig.json` の `core.actualDir` に画像ディレクトリを指定し、プラグイン設定を `plugins` に記述する。

## 変更履歴

- 2026-12-26: 初回登録
