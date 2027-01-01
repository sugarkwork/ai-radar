---
name: "outprinted"
genre: "coding-agent"
url: "https://github.com/outprinted/outprinted"
repo: "outprinted/outprinted"
flags: ["unverified"]
risk_notes: "印刷例、チェック結果、対応機器・プリセットなどREADMEの効果や対応範囲は作者の説明で、独立した実機検証は未確認。FEAは均質固体を仮定した未校正の推定とREADMEに記載。"
stars: 96
forks: 13
open_issues: 1
size_kb: 16360
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-30"
archived: false
license: "AGPL-3.0"
commits_30d: 55
commits_90d: 55
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138650660791058667"]
fetched_at: "2027-01-01T04:03:16.227009+00:00"
---

# outprinted

## 出来ること

- コーディングエージェントからbuild123dのPythonコードでパラメトリックな部品を作成し、寸法スライダーで調整できる。薄壁、オーバーハング、開いたメッシュ、パラメータ範囲、転倒、ジョイント干渉などの印刷前チェック、アプリ内スライス、STEP・STL・3MF・GLB・MJCF・寸法図へのエクスポートをREADMEが説明している。MuJoCoによる剛体シミュレーションと線形弾性FEAはLabs機能。

## 目的・背景

- ローカル環境で、編集可能なbuild123d Pythonソースを使って寸法に合う部品を設計し、チェックやスライスを行うためのCADワークショップとして紹介されている。

## 依存関係

- READMEのCLI導入手順ではNode.js 22.18以上が必要。CAD・シミュレーション・スライスはローカルで動作するとREADMEに記載されている。エージェントは別途接続して利用する。

## 実行条件

- CLIは `npx outprinted install` で導入する。READMEはmacOS、Windows、Linux向けデスクトップアプリも案内している。CLI導入時にアプリを250〜450 MBダウンロードすると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.18以上を用意し、`npx outprinted install` を実行する。接続したエージェントを再起動して部品作成を依頼する。

## 変更履歴

- 2027-01-01: 初回登録
