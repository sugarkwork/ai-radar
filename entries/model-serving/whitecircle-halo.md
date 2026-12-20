---
name: "Halo"
genre: "model-serving"
url: "https://github.com/whitecircle/halo"
repo: "whitecircle/halo"
license: "unknown"
stars: 2756
language: "Python"
created: "2026-08-26"
updated: "2026-12-15"
forks: 1421
open_issues: 55
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 72149
archived: false
flags: ["unverified"]
risk_notes: "元投稿のQwen3-4B追加学習時の7.9GiBという値は添付READMEでは確認できない。ライセンスの詳細は不明。最短インストール手順は添付READMEが途中で切れているため確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/rS_alonewolf/status/2134644237018804714"]
fetched_at: "2026-12-20T21:49:39.237352+00:00"
---

# Halo

## 出来ること

- READMEによると、事前学習、SFT、選好最適化、蒸留、非同期マルチターンRLに対応する。Hugging Faceモデルに並列化を適用し、標準のSafeTensorsチェックポイントを使用する。

## 目的・背景

- White Circleが開発するモデル学習フレームワーク。単一GPUから複数ノードまで共通のコードベースを使用する。性能比較はREADMEに掲載された開発元の報告で、独立検証は未実施。

## 依存関係

- 分散処理にはPyTorchのFSDP2、DTensor、DeviceMeshを使用し、Expert Parallelismの通信にはDeepEPを使用する。非同期RLではRayとvLLMまたはSGLangを利用する。

## 実行条件

- 単一GPUまたは複数ノードでの学習を想定。EPはCP・TP・ETPと組み合わせ可能。PPはEPまたはETPと組み合わせ可能。GPU別の完全な要件と最低メモリ量は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startはInstallationまで確認できるが、通常の学習環境の導入コマンドは添付範囲外。公式ドキュメント https://whitecircle.com/halo/docs と examples/ への案内がある。

## 変更履歴

- 2026-12-20: 初回登録
