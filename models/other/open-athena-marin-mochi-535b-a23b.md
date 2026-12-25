---
name: "Marin Mochi 535B-A23B"
genre: "other"
url: "https://huggingface.co/open-athena/Marin-Mochi-535B-A23B"
model: "open-athena/Marin-Mochi-535B-A23B"
license: "openmdw-1.1"
flags: ["unverified"]
risk_notes: "mainは最終262K版ではなく平均化された65K版。最終版はstep-393491。262K版の推論には追加の実装対応が必要で、数値的一致は未検証。公式発表では一部ベンチマークの学習データ混入を報告しており、公平に比較できる評価には制約がある。"
downloads: 1938
likes: 50
created: "2026-11-03"
updated: "2026-11-20"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123416009478471722"]
fetched_at: "2026-12-25T03:11:04Z"
---

# Marin Mochi 535B-A23B

## 出来ること

- 535.48Bの保存パラメータを持ち、トークン当たり約22.76Bの非埋め込みパラメータを活性化するMoE基盤モデル。異なる学習段階の重みを比較する研究や、追加学習の開始点として利用できる。指示調整済みアシスタントではない。

## 目的・背景

- Open Athenaの公式発表によると、18.2兆トークンの事前学習過程から57チェックポイントを公開。うち10件は長文脈拡張段階に由来する。学習段階による挙動の変化を調査するための研究資料。

## 収録ファイル

- 各step-NブランチにBF16重みを収録。mainとmergedは11チェックポイントを平均化した65K版。モデルカード記載のmainの重みは193個のsafetensorsシャード、約1.071 TB。トークナイザー、設定、エクスポート情報も付属。オプティマイザーとデータローダーの状態は含まれない。

## 実行条件

- 配布元はsplit-expert loaderを備えたMarinのvLLM forkを指定。262Kのschema 3版にはglobal-query log scaling対応も必要。汎用Transformersによる読み込みとサービング起動手順は未検証。完全に同じ学習の再開には追加の状態情報が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 目的のstep-Nブランチを選び、そのモデルカードとconfig.jsonで学習段階・文脈長・元リビジョンを確認する。完了済みチェックポイントの確認にはhf-upload-manifest.jsonを参照する。生成には対応するMarin vLLM forkを使用し、テキスト補完として入力する。

## 変更履歴

- 2026-12-25: 初回登録
