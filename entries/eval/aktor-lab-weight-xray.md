---
name: "weight-xray"
genre: "eval"
url: "https://github.com/aktor-lab/weight-xray"
repo: "aktor-lab/weight-xray"
license: "MIT"
stars: 91
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 12
open_issues: 0
commits_30d: 23
commit_cadence: "daily"
commits_90d: 23
size_kb: 2253
archived: false
flags: ["unverified"]
risk_notes: "投稿にある422B MoEモデルの死神経元75.46%という結果は、添付READMEでは確認できません。READMEに記載された個別モデルの読取量の例と、この投稿の測定結果は区別してください。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135597379126747149"]
fetched_at: "2026-12-23T17:27:05.033379+00:00"
---

# weight-xray

## 出来ること

- 公式READMEでは、公開モデルをHTTP Rangeで部分読み込みして行う7項目のhealth診断、監査・差分比較、ローカル重みのpruneとverify、ローカルWeb UIを案内しています。作者はGPUや全シャードのダウンロードなしで実行できると説明しています。EXL3とFITQでは量子化重みから死神経元を測定できず、結果を「not measurable」とする仕様もREADMEに記載されています。

## 目的・背景

- 大きなオープンウェイトLLMの重みを全量取得する前に、異常やモデル間の健康状態の変化を調べ、ローカル重みの剪定と検証を行う用途として作者が紹介しています。診断結果や剪定後の有効性は、READMEの機能説明と個別の実測結果を分けて評価してください。

## 依存関係

- READMEはPython 3.10以上とnumpyを挙げています。可視化用のインストール例にはpillowを追加しています。READMEの説明では公開モデルの利用にHugging Faceログインは不要です。

## 実行条件

- READMEの例では、公開モデルのhealth診断をCPUで実行し、HTTP Rangeで読み込みます。ローカルのpruneはBF16/F16/F32重みが対象で、FP8重みは拒否されます。EXL3/FITQでは死神経元を測定できません。per-layerとragged形式は、それぞれmanifestや形式を扱える推論エンジンの対応が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例（quickモード、最大0.5 GBの予算）: `weight-xray health mistralai/NemoChonk-Nano-95B-A7B-Preview --out ./health-out --mode quick --max-gb 0.5`。uvxで一時実行する場合は、READMEの例に従い `uvx --with pillow --from git+https://github.com/aktor-lab/weight-xray weight-xray audit mistralai/NemoChonk-Nano-95B-A7B-Preview --out ./audit-out --mode quick --max-gb 0.3`。

## 変更履歴

- 2026-12-23: 初回登録
