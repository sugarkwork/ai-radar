---
name: "AI Image Bridge"
genre: "image-gen"
url: "https://github.com/FURUYAN1234/ai-image-bridge"
repo: "FURUYAN1234/ai-image-bridge"
license: "MIT"
stars: 0
language: "C++"
created: "2026-11-13"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 29
size_kb: 8970
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindows x64・CLIP STUDIO PAINT EXを対象とし、PRO、他OS、英語版ホストでの読み込みは未確認としている。実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:28:08.073295+00:00"
---

# AI Image Bridge

## 出来ること

- READMEによると、CLIP STUDIO PAINTの現在のカラーラスターレイヤーをOpenAIまたはGeminiの画像APIで編集する。人物や物の追加、置き換え、消去と周囲の背景補完を指示でき、必要に応じて位置の目安や見本画像を指定する。候補を確認してから適用またはPNG保存し、保持した候補間の移動は追加のAPI呼び出しなしで行えると説明されている。レイヤー全体がモデルに送信され、指定外の背景や人物も変わる場合があるため結果全体を確認するよう案内されている。

## 目的・背景

- CLIP STUDIO PAINT上で画像APIを使った画像編集を行うためのプラグイン。READMEではローカルGPUモデル、Python、ComfyUIは不要としている。

## 依存関係

- OpenAIまたはGeminiの画像APIを利用できるAPIキーと、選択した提供元へのHTTPS接続が必要。READMEはAPI利用料金が発生し得ると説明している。

## 実行条件

- README記載の対象環境はWindows x64およびCLIP STUDIO PAINT EX。従来の編集検証環境としてEX 4.1.4が記載されている。PRO、他OS、英語版ホストでのプラグイン読み込みは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 作業を保存し、必要なら対象レイヤーを複製する。クリスタ側の選択範囲を解除する。2. READMEの案内に従ってソースZIPを展開し、Windowsでビルドしてパッケージを作る。3. CLIP STUDIO PAINTを終了し、生成されたパッケージ内のInstall.cmdを実行する。4. CLIP STUDIO PAINTで「フィルター → AI Image Bridge (Compatibility SDK) → AI画像編集...」を開く。5. OpenAIまたはGeminiを選択してAPIキーを入力し、モデル取得後に画像モデルが表示されることを確認する。6. 追加・置き換え・消去を選び、指示を入力して生成する。候補全体を確認してから適用またはPNG保存する。

## 変更履歴

- 2026-12-26: 初回登録
