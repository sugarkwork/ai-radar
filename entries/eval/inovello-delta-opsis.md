---
name: "Delta Opsis"
genre: "eval"
url: "https://github.com/Inovello/delta-opsis"
flags: ["unverified"]
risk_notes: "測定値、精度、再現性に関する記述はリポジトリ作者の報告で、独立検証は未確認。GPU測定の再実行にはモデルの別途取得が必要。CPUでの前処理測定から推定した約285 msは5090上で未実測。画像ID再利用時のクリック精度も未確認。 GitHub APIでライセンスを確認できていません。"
repo: "Inovello/delta-opsis"
stars: 1
forks: 0
open_issues: 0
size_kb: 343
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2136825930731393482"]
fetched_at: "2026-12-27T02:34:10.509578+00:00"
---

# Delta Opsis

## 出来ること

- READMEに、全画面画像の送信と、前回画像をキャッシュして変更領域を送る方式との比較記録がある。各方式のレイテンシ、サンプル数、クリック精度、変更領域を送れた割合、運用上の判断材料を掲載している。`verify_closeout.py`でREADME中の数値をraw logsから再計算できると作者は説明している。

## 目的・背景

- 単一の32 GB GPUで、画面の変更部分だけを送る方式がローカルのcomputer-useモデルをリアルタイムに近づけるか検証した記録。作者は全画面送信との差が運用上小さいとしてプロジェクトを終了したと説明している。

## 依存関係

- 作者の測定環境はQwen4-35B-A3BのRadixArk NVFP4チェックポイント、vLLM、RTX 5090（32 GB）。GPU測定の再実行やCPU loader checkにはモデルの別途取得が必要とREADMEにある。依存パッケージの完全な一覧はREADME本文からは確認できない。

## 実行条件

- 測定はthinkingを無効にし、同時に1リクエストで実施。時間はHTTPリクエスト送信からクリック出力の最終トークンまでで、画面キャプチャとネットワーク遅延を含まない。数値の再計算は`python verify_closeout.py`と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の数値を確認する場合は、リポジトリを取得し、READMEの手順どおり`python verify_closeout.py`を実行する。GPU測定を再現する場合は、README記載のモデルと環境が別途必要。実行結果の独立確認は未実施。

## 変更履歴

- 2026-12-27: 初回登録
