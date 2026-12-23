---
name: "UltraFast Embodied"
genre: "model-serving"
url: "https://github.com/ultrafast-embodied/ultrafast-embodied"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿のLento「神经网络负载提速3.56×」は、READMEのRUA/Lento評価で示された平均action gapの2.05×と異なる。投稿値とREADME値の指標・評価条件の対応は確認できない。 投稿のLento「神经网络负载提速3.56×」は、公式READMEの8×A800・LIBERO-10評価における平均action gapの2.05×と異なる。指標・条件が一致するか確認できないため、投稿値は採用せず、READMEの測定内容として記載する。投稿にある自動調整の所要時間やPersistent Runtime等の説明は、添付READMEでは確認できない。"
repo: "ultrafast-embodied/ultrafast-embodied"
stars: 98
forks: 7
open_issues: 0
size_kb: 20929
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2135395822925987902"]
fetched_at: "2026-12-23T06:16:25.472089+00:00"
---

# UltraFast Embodied

## 出来ること

- 公式READMEによると、VLAは単一のRTX 4090またはRTX 5090でGR00T N1.7のvision-language-action推論を実行し、カメラ画像・ロボット状態・言語指示からアクション系列を生成する。RUAは8基のA800 80 GB GPUでLento 1.0を実行する。README掲載の評価では、VLAのエンドツーエンド遅延はRTX 4090で10.200 ms、RTX 5090で4.7207 ms。RUAのLIBERO-10評価では平均action gapが公式vLLM runtimeの1,594.5 msから778.1 msとなり、2.05×と報告されている。これらはREADME記載の特定条件での結果であり、他の環境での効果を保証しない。

## 目的・背景

- 具身AI向けに、GR00T N1.7のVLA推論とLento 1.0のロボット操作エージェント推論を高速化するフレームワークとして説明されている。

## 依存関係

- README記載の共通条件はLinux x86-64、Python 3.12、venv、Git、Bash、g++。初回実行時に依存関係のインストールとカーネルのビルドを行う。VLAはPyTorch 2.9.0+cu128、RTX 4090ではCUDA Toolkit 12.x（12.4でテスト）、RTX 5090ではToolkit 13.0。RUAはPyTorch 2.13.0とCUDA 13対応ドライバーを記載。モデル・データや各プロジェクト固有の追加条件も必要。

## 実行条件

- VLAはRTX 4090またはRTX 5090を各1基使用。RUAはA800 80 GBを8基使用。READMEではモデルやデータへのアクセス設定、システムパッケージの導入が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/ultrafast-embodied/ultrafast-embodied.git`、`cd ultrafast-embodied`。VLAは対象GPUに応じて `python3 VLA/GR00T-N1.7/scripts/quickstart.py --gpu 4090` または `python3 VLA/GR00T-N1.7/scripts/quickstart.py --gpu 5090` を実行する。GR00TとCosmos-Reason2-2Bへのアクセス設定が事前に必要。

## 変更履歴

- 2026-12-23: 初回登録
