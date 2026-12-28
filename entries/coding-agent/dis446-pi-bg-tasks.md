---
name: "pi-bg-tasks"
genre: "coding-agent"
url: "https://github.com/dis446/pi-bg-tasks"
repo: "dis446/pi-bg-tasks"
license: "MIT"
stars: 4
language: "TypeScript"
created: "2026-11-05"
updated: "2026-11-20"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 976
archived: false
flags: ["unverified"]
risk_notes: "READMEにはコードの実行条件としてpi 1.5以降、Node 22.19以降、LinuxまたはmacOS（Windowsは未テスト）と記載。README記載の機能・効果は作者の説明であり、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2125122377369432463"]
fetched_at: "2026-12-28T00:22:02.447310+00:00"
---

# pi-bg-tasks

## 出来ること

- Piのbashコマンドをバックグラウンドで継続実行し、タスクカードに状態や進捗を表示する。コマンド出力中の進捗表記や`PI_PROGRESS` / `PI_CHECKPOINT`マーカーを扱い、完了時は次のターンへの通知または即時wakeを設定できる。`bg`で一覧・状態・出力確認・待機・キャンセルなどを行い、`wait_for`ではコマンドによる条件確認を定期実行する。READMEでは、フォアグラウンド実行がhandoff予算を超えた場合にプロセスを終了・再実行せずバックグラウンドへ引き継ぐと説明している。

## 目的・背景

- 長時間コマンドの実行中にモデルがsleepループでターンを消費するのを避け、作業を続けながら完了通知を受け取るためのPi拡張。

## 依存関係

- READMEによると外部依存関係は不要。

## 実行条件

- README記載の要件はpi 1.5以降（`@earendil-works/pi-coding-agent`）、Node 22.19以降、LinuxまたはmacOS。Windowsは未テスト。拡張はPOSIXプロセスグループを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install npm:@dis446/pi-bg-tasks`でインストールする。READMEには、導入後にPiへ「Run the test suite in the background and tell me when it finishes.」のように自然言語で依頼する例がある。checkoutから一度だけ有効にする場合は`pi -e npm:@dis446/pi-bg-tasks`。

## 変更履歴

- 2026-12-28: 初回登録
