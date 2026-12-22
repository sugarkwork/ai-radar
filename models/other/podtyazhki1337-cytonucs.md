---
name: "CytoNucs"
genre: "other"
url: "https://huggingface.co/Podtyazhki1337/cytonucs"
model: "Podtyazhki1337/cytonucs"
license: "other"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカード本文は取得できず、重みの具体的なライセンスと全収録ファイルは未確認。配布メタデータのlicenseはother。コードのMITライセンスを重みの利用条件に適用できるかは不明。性能は作者の報告に基づく。"
downloads: 0
likes: 0
created: "2026-11-19"
updated: "2026-12-20"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2134829398411084138"]
fetched_at: "2026-12-21T10:47:36Z"
---

# CytoNucs

## 出来ること

- 2D画像や3Dボリューム中の入れ子構造をインスタンス単位で分割する。核と細胞全体などのマスクを生成し、子オブジェクトと親オブジェクトの対応を出力する。作者は顕微鏡画像やCTでの評価を報告している。対象データに適した重みと入力チャネルが必要。

## 目的・背景

- 核がどの細胞に属するかなど、領域の分割と階層間の対応付けを同時に扱うためのモデル。StarDistによる候補生成に、プロンプトに基づくマスク精緻化と親子対応付けを組み合わせる。

## 収録ファイル

- 公式READMEの推論例では、helacytonuc_e7_clean/config.jsonとweights_best.weights.h5を使用する。READMEは学習済み重みと設定、校正済み推論設定の配布を説明している。配布ページの全ファイル一覧は取得できていない。

## 実行条件

- READMEのDocker手順はLinux、NVIDIA GPU、Docker、NVIDIA Container Toolkitを想定。Python環境は3.10、TensorFlow 2.18、StarDist 0.9.1、CSBDeep 0.8.1、NumPy 1.26を記載。作者はRTX A5000 24 GBでの試験とCPU推論の低速動作を報告している。コードはMIT、同梱HydraStarDistはBSD-3-Clause。重みの利用条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式リポジトリを取得し、READMEに従って環境を準備する。Docker利用例は `docker/run.sh segment helacytonuc_e7_clean my_images my_labels`。初回はコンテナと重みが取得されると作者は説明している。出力はnucleus、cytoplasmのラベル画像とparentsのJSON。Dockerを使わない場合は `hf download Podtyazhki1337/cytonucs --include "helacytonuc_e7_clean/*" --local-dir models` で対象を取得し、`python predict.py --config models/helacytonuc_e7_clean/config.json --weights models/helacytonuc_e7_clean/weights_best.weights.h5 --input my_images/ --output my_labels/` を使用する。

## 変更履歴

- 2026-12-22: 初回登録
