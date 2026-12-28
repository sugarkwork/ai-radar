---
name: "Structured Steering"
genre: "coding-agent"
url: "https://github.com/pirate/codex-structured-steering"
repo: "pirate/codex-structured-steering"
license: "unknown"
stars: 13
language: "Python"
created: "2026-08-11"
updated: "2026-08-13"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5610
archived: false
flags: ["unverified"]
risk_notes: "READMEと取得済みリポジトリ情報からライセンスを確認できないため、利用・改変の条件は不明。機能説明は作者による記述で、独立した実機検証や効果測定は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137169199848149279"]
fetched_at: "2026-12-28T03:11:11.227573+00:00"
---

# Structured Steering

## 出来ること

- 作者の説明では、Codexのセッション履歴から暗黙の前提や繰り返し反転した希望を拾い、画面上のトグルや選択式コントロールとして表示する。ユーザーは値の編集や固定ができ、変更されたコントロールはCodexのフック経由で追加コンテキストに反映される。

## 目的・背景

- コーディングエージェントがテスト範囲や互換性方針などを推測し、後から会話で修正すると文脈に往復が増える、という課題を扱う。作者は、判断をセッションごとの構造化された状態として扱い、変更時に主エージェントへ渡す設計を説明している。

## 依存関係

- READMEではCodexの4種類のフック（SessionStart、UserPromptSubmit、PreToolUse、PostToolUse）を使用すると説明。ウォッチャー用サブエージェントはツールを持たず、ファイルを編集できない設定とされる。

## 実行条件

- READMEが示す利用対象はChatGPT.appまたはiTerm.app内のcodex CLI。投稿者はmacOS、Python 3、Xcode Command Line Tools、ログイン済みcodex CLIが必要と述べている。READMEにOSや必要バージョンの詳細は確認できず、条件の詳細は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、セッション状態を `python3 observer.py --thread <thread-id> --get` で取得し、`python3 observer.py --thread <thread-id> --set <control-id> <value> --expected-revision <revision>` で更新する。期待revisionより新しい状態が保存済みの場合、更新は拒否される。配布案内としてREADMEにはStructured Steering.appのダウンロードリンクも記載されている。

## 変更履歴

- 2026-12-28: 初回登録
