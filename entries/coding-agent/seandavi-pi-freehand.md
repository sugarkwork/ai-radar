---
name: "pi-freehand"
genre: "coding-agent"
url: "https://github.com/seandavi/pi-freehand"
repo: "seandavi/pi-freehand"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは高性能なフロンティアモデル向けとし、低 tier モデルでは従来型ハーネスの方が優れると予想しています。これはREADME上の説明であり、この候補について独立検証した結果ではありません。 GitHub APIでライセンスを確認できていません。"
stars: 75
forks: 7
open_issues: 2
size_kb: 127
language: "TypeScript"
created: "2026-12-05"
updated: "2026-12-27"
archived: false
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130195885929669104"]
fetched_at: "2027-01-02T05:38:56.516289+00:00"
---

# pi-freehand

## 出来ること

- PiにFreehand modeを追加し、モデルにbashと設定済みのMCPサーバーを使わせます。ターンごとの使用量メーター、任意のドル・トークン予算、bashから起動した子Piの使用量集計に対応するとREADMEに記載されています。

## 目的・背景

- Microsoft ResearchのFreehandを参考に、短い実行時説明、シェル、使用量メーターをPiで使えるようにする拡張です。READMEによると、Freehandの編集可能なトランスクリプト機能は含めず、プロンプトキャッシュ維持などを理由に挙げています。

## 依存関係

- PiとNode.jsが必要です。

## 実行条件

- README記載の要件はPi 1.8以上、Node.js 22.19以上です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install git:github.com/seandavi/pi-freehand` でインストールします。2. `pi --freehand` でFreehand modeを起動します。予算を設定する場合は `PI_FREEHAND_BUDGET_USD=5 pi --freehand` のように環境変数を指定します。

## 変更履歴

- 2027-01-02: 初回登録
