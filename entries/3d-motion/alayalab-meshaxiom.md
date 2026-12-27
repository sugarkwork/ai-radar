---
name: "MeshAxiom"
genre: "3d-motion"
url: "https://github.com/AlayaLab/MeshAxiom"
repo: "AlayaLab/MeshAxiom"
license: "Apache-2.0"
stars: 155
language: "Python"
created: "2026-10-15"
updated: "2026-12-02"
forks: 7
open_issues: 2
commits_30d: 20
commit_cadence: "daily"
commits_90d: 56
size_kb: 1760
archived: false
flags: ["unverified"]
risk_notes: "READMEによればworkflow toolsとdocumentationは未整備です。モデル重みとサードパーティコンポーネントにはコードとは別の利用条件があります。投稿にある生成時間・面数・Agentのトークン消費や処理時間の数値は、添付READMEでは確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Maxdkhye/status/2131734295957897559"]
fetched_at: "2026-12-27T09:59:11.292910+00:00"
---

# MeshAxiom

## 出来ること

- 1枚の画像と目標面数を指定して三角形メッシュを生成します。READMEでは、頂点を疎なoctree上に配置し、続いて頂点から三角形を予測する構成と説明されています。CLI、Python API、ローカルWeb UIで生成でき、出力にはGLB、OBJ、JSON、NPZ形式のファイルが含まれます。

## 目的・背景

- READMEは、メッシュを参照画像と生成設定に結び付け、Agentがメッシュを確認・編集できること、シーンプログラムで複数インスタンスを配置・アニメーションできることを説明しています。投稿が述べる下流Agentのコスト削減やベンチマーク数値は、添付READMEからは確認できません。

## 依存関係

- READMEのインストール例は、Python 3.11または3.12、CUDA版PyTorch 2.7を指定し、geometry・hub・background・postprocess extrasをインストールします。モデル重みを別途ダウンロードする手順もあります。

## 実行条件

- README記載の環境はLinux、Python 3.11または3.12、CUDA版PyTorch 2.7です。GPUメモリが不足する場合は、config.jsonのruntime.geometry_worker_residencyを"sequential"にする回避策が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、`python -m pip install -e '.[geometry,hub,background,postprocess]'`でインストール、`hf download AlayaLab/MeshAxiom-Base --local-dir models/MeshAxiom-Base`で重みを取得します。続いて`meshaxiom generate --config models/MeshAxiom-Base/config.json --image examples/reference.png --background keep --face-budget 4000 --output outputs/cockpit`を実行します。写真や透過PNGでは`--background keep`を省略する例も記載されています。

## 変更履歴

- 2026-12-27: 初回登録
