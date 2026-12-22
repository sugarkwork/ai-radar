---
name: "Standard Open SO-100 & SO-101 Arms"
genre: "other"
url: "https://github.com/TheRobotStudio/SO-ARM100"
flags: ["unverified"]
risk_notes: "SO-100の文書は非推奨。SO-101の組み立て・設定手順は外部ガイドを参照。提供READMEでは部品表の末尾とライセンス本文を確認できない。"
repo: "TheRobotStudio/SO-ARM100"
stars: 8592
forks: 810
open_issues: 98
size_kb: 198163
language: "unknown"
created: "2024-05-10"
updated: "2026-11-20"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:03:05.506603+00:00"
---

# Standard Open SO-100 & SO-101 Arms

## 出来ること

- SO-100／SO-101ロボットアームの製作資料、部品調達先、キット販売先を参照できる。SO-101はLeRobotとの連携を想定している。

## 目的・背景

- RobotStudioとHugging Faceによるアーム設計。作者によるとSO-101では配線とリーダー側モーターを更新し、ギア取り外し不要の組み立てにした。

## 依存関係

- 自作時はサーボ、モーター制御基板、電源、USB-Cケーブル、3Dプリント部品などが必要。ソフトウェア連携にはLeRobotを使用する。

## 実行条件

- リーダー側は7.4Vモーター。フォロワー側に12V版を選ぶ場合は12V・5A以上の電源が必要。OSとソフトウェアのバージョン条件は提供READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 部品表から部品を調達し、部品を3Dプリントまたは購入する。組み立て済みアームやキットも選択可能。2. https://huggingface.co/docs/lerobot/so101 の組み立てガイドに従う。3. 同ページのLeRobotチュートリアルで設定する。

## 変更履歴

- 2026-12-22: 初回登録
