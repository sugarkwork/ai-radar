---
name: "Voyager"
genre: "other"
url: "https://github.com/voyager-crew/voyager"
repo: "voyager-crew/voyager"
license: "GPL-3.0"
stars: 21091
language: "TypeScript"
created: "2025-10-04"
updated: "2026-12-26"
forks: 714
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 92779
archived: false
flags: ["unverified"]
risk_notes: "機能・対応サイトはREADMEの説明に基づく。独立した動作確認は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2131051346648281134"]
fetched_at: "2026-12-28T00:35:08.112231+00:00"
---

# Voyager

## 出来ること

- Gemini、AI Studio、ChatGPT、Claude、DeepSeek、Kimi向けに、フォルダー、会話のタイムライン、エクスポート、数式コピーなどの機能を提供するとREADMEに記載。JSONプラグインで対象サイトやスタイル、DOM操作を指定できる。プラグインはコードを実行せず、無効化すると変更が取り除かれるとREADMEは説明している。

## 目的・背景

- サイトごとのページ要素の定義、共通機能のプリミティブ、JSONプラグインを分離し、サイト側の変更への対応や機能拡張をしやすくする設計として説明されている。

## 依存関係

- READMEの提示範囲では、利用者向けの依存関係の全容は確認できない。

## 実行条件

- READMEの提示範囲では、対応ブラウザーの詳細な要件や実行環境の条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語READMEへのリンクがある。製品機能での日本語入力・出力対応は提示されたREADMEから確認できない。（出典: https://github.com/voyager-crew/voyager）

## 最短手順

- 手動でプラグインを作る場合は、README記載のコマンド `npx create-voyager-plugin@latest init my-plugin --site claude` で初期化し、`check` でインポート時と同じチェックを実行する。

## 変更履歴

- 2026-12-28: 初回登録
