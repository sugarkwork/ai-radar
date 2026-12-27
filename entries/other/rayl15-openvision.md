---
name: "OpenVision"
genre: "other"
url: "https://github.com/rayl15/OpenVision"
repo: "rayl15/OpenVision"
license: "MIT"
stars: 277
language: "Swift"
created: "2026-02-09"
updated: "2026-12-27"
forks: 93
open_issues: 7
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 24
size_kb: 79270
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは「Meeting Notes」の説明途中で終わっているため、ビルド・導入手順など後続の記載は確認できていない。端末内処理の説明はREADMEの記載であり、独立した実機検証ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125107148011327638"]
fetched_at: "2026-12-27T22:30:30.700248+00:00"
---

# OpenVision

## 出来ること

- Meta Ray-BanスマートグラスをAIアシスタントに接続するiOSアプリ。READMEは、SmolVLM2選択時の端末内写真QAとオフラインのライブ映像モードを説明している。ライブモードではグラスのカメラ映像を使って質問でき、音声認識、回答生成、読み上げを端末内で行うとしている。会議メモについても、音声と文字起こしは端末内に留まり、要約は選択中のAIバックエンドを使うと記載。

## 目的・背景

- グラスのカメラや音声入力を使い、クラウドAIまたは端末内AIで質問応答やハンズフリー操作を行うことを目的とする。READMEは、端末内処理についてプライバシーとオフライン利用を利点として説明している。

## 依存関係

- READMEに記載された端末内機能はApple MLX上のモデル（ライブ映像はSmolVLM2）を利用する。Apple IntelligenceはiOS 26以降。ほかの機能は選択するAIバックエンドやサービスに依存する。

## 実行条件

- READMEのバッジにはiOS 18+とある。Apple Intelligence利用はiOS 26+。ライブ映像の端末内処理にはローカルモデルとしてSmolVLM2を選択する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEで確認できた範囲では、ローカルモデルにSmolVLM2を選び、グラスに向かって「Ok Vision, start video stream」と話してライブモードを開始する。停止時は「stop video」と話す。導入・ビルド手順は添付READMEの範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録
