---
name: "burner"
genre: "agent-framework"
url: "https://github.com/useburner/burner"
flags: ["unverified"]
risk_notes: "プライバシー、アクセス制御、購入・送信・投稿の確認動作はREADMEの説明であり、独立した検証は未確認。"
repo: "useburner/burner"
stars: 18
forks: 2
open_issues: 0
size_kb: 4628
language: "Python"
created: "2026-10-01"
updated: "2026-10-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/WillyK09174840/status/2136101347883897247"]
fetched_at: "2026-12-24T15:30:19.249727+00:00"
---

# burner

## 出来ること

- AIアシスタントが自宅の予備Android端末を使い、画面の読み取り、タップ、文字入力、アプリやリンクの起動、スクリーンショット取得を行うCLIツール。READMEはアプリ操作やBluetooth機器の利用例を挙げている。

## 目的・背景

- スマートフォン上のアプリや自宅のBluetooth機器など、AIアシスタントが直接扱いにくいものを、家庭内の実機を介して利用する目的。READMEではMuseをAIアシスタントとして利用すると説明している。

## 依存関係

- README記載では、予備のAndroid端末、無料のTailscaleアカウント、Museが必要。端末との接続にはAndroidのワイヤレスデバッグを使い、Tailscale経由または同一ネットワーク内の自宅Wi-Fi経由で通信する。

## 実行条件

- READMEでは、端末を自宅で充電したまま画面が点灯する設定にしておくよう案内している。再起動後は復帰まで約2分かかる場合があり、初回接続は再試行が必要なことがある。iPhone対応はREADME上で将来予定とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AIアシスタントに「Connect to https://useburner.si/skill.md」と渡す。READMEによると、アシスタントがガイドを読み、その後のセットアップを案内する。詳細な手順とコマンドはSKILL.mdにあると記載されている。

## 変更履歴

- 2026-12-24: 初回登録
