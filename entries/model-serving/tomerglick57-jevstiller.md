---
name: "Jevstiller"
genre: "model-serving"
url: "https://github.com/tomerglick57/Jevstiller"
repo: "tomerglick57/Jevstiller"
license: "Apache-2.0"
stars: 91
language: "Python"
created: "2026-09-21"
updated: "2026-12-01"
forks: 14
open_issues: 10
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 7419
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/GitTrend0x/status/2130656319111671880"]
fetched_at: "2026-12-10T12:25:42.418814+00:00"
---

# Jevstiller

## 出来ること

- Jevへの分類リクエストから得た回答を使ってタスクごとの小型ローカルモデルを学習し、設定した一致率目標を満たすと、多くのリクエストをローカルで応答する。信頼度の低い入力や新規入力、ランダム監査分はJevへ転送する。READMEはローカル応答の遅延やベンチマーク結果も示しているが、これらは作者による報告。Jevとの一致は正解率を意味せず、Jevが誤れば同じ誤りをする、とREADMEは明記している。

## 目的・背景

- Jevへの反復分類呼び出しに伴う遅延、API呼び出し、レート制限への依存を減らす用途として、既存サービスとJevの間にプロキシを置く構成をREADMEが説明している。ローカル回答とJevへの転送を使い分け、監査で設定した一致契約が崩れた場合はJevへフォールバックする設計。

## 依存関係

- README記載では、Pythonパッケージとして利用でき、GPU用の追加依存は `jevstiller[gpu]` で導入する。GPU追加はPyTorchで、CUDAが利用可能な場合に使われる。Dockerイメージによる起動方法も記載。

## 実行条件

- README記載の要件はPython 3.10以上。CPUで動作し、GPUはエンコーダを高速化する。Jev SDKの接続先をJevstillerのURLに向け、呼び出し側サービスが `TYPESAFE_API_KEY` を保持する構成が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `docker run -d -p 8080:8080 -v jevstiller-data:/data ghcr.io/tomerglick57/jevstiller:0.6.1` で起動し、Jev SDKを使う各サービスで `TYPESAFE_BASE_URL` をJevstillerに向ける。Pythonで使う場合は `pip install jevstiller` の後 `jevstiller serve --config deploy/jevstiller.toml` を実行する方法も示されている。READMEは利用前にTypeSafeの規約を読むよう案内している。

## 変更履歴

- 2026-12-10: 初回登録
