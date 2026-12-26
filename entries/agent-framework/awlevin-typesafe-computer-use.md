---
name: "typesafe-computer-use (jev)"
genre: "agent-framework"
url: "https://github.com/awlevin/typesafe-computer-use"
repo: "awlevin/typesafe-computer-use"
license: "MIT"
stars: 1341
language: "Python"
created: "2026-09-16"
updated: "2026-09-29"
forks: 125
open_issues: 36
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 38
size_kb: 911
archived: false
flags: ["unverified"]
risk_notes: "README記載の費用・速度比較はプロジェクト作者による測定結果です。READMEは比較条件の一部を説明していますが、独立した再現確認はありません。Windows対応はexperimentalとされています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136816912818409615"]
fetched_at: "2026-12-26T21:57:10.208506+00:00"
---

# typesafe-computer-use (jev)

## 出来ること

- READMEによると、入力した英語の目標に向けてMacの画面を読み、次の操作を選んでマウスやキーボードを動かすデスクトップ操作エージェントです。Vision OCRとアクセシビリティツリーから画面情報を取得し、TypeSafeの分類器が操作候補を選びます。操作はコードで決定的に実行し、分類器が停止した後にwriterが画面を読んで回答します。writerは操作を選択しません。

## 目的・背景

- READMEでは、多くのデスクトップ操作には大規模モデルによる計画より、短い候補からの選択で足りるという設計意図を説明しています。README掲載の比較では、同じスクリーンショットと目標に対する1回の判断について、TypeSafe利用時の費用を$0.0002、Claude Opus 5利用時を$0.032と記載しています。作者は、日付の読み取りと比較は別途決定的な状態処理として実装する必要があるとも説明しています。これらはREADME内の作者報告で、独立測定ではありません。

## 依存関係

- READMEに記載された必須条件はTypeSafe APIキーです。Anthropic APIキーは、自由文入力、writer提案URL、最終回答に使う場合のみ任意で必要です。インストールにはuvを使います。writerはLM Studio、OllamaなどのOpenAI互換サーバーにも設定できるとREADMEにあります。

## 実行条件

- README記載の通常の実行条件はmacOS 14以降、Python 3.12以降、uvです。Windows 10/11はexperimental扱いです。実操作には端末へのScreen RecordingとAccessibilityの権限付与が必要で、READMEは実マウス・キーボードを操作するためdry runから始めるよう案内しています。設定や挙動は0.xリリース間で変わる可能性があるとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`uv sync`を実行して`.env.example`を`.env`へコピーし、必要なAPIキーを設定する流れです。`uv run clicker "open the Playground"`はdry runで、`--act`を付けると実操作します。READMEは、最初にdry runを使うよう案内しています。

## 変更履歴

- 2026-12-26: 初回登録
