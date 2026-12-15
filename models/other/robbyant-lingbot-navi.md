---
name: "LingBot-Navi"
genre: "other"
url: "https://huggingface.co/robbyant/lingbot-navi"
model: "robbyant/lingbot-navi"
license: "apache-2.0"
downloads: 0
likes: 14
created: "2026-11-25"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "公式モデルページでは「Downloads are not tracked for this model」とされており、0は実ダウンロード数を示さない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rosclaw_io/status/2126162810115657757"]
fetched_at: "2026-12-15T08:34:56Z"
---

# LingBot-Navi

## 出来ること

- 公式モデルカードでは、Navigation Transformerが視覚的グラウンディング、画像位置推定、座標ナビゲーション、探索を扱い、Local Plannerが局所実行を担うと説明している。公式READMEには空間メモリ構築、物体グラウンディング、画像位置推定、座標ナビゲーション、予測経路の実行、フロンティア探索の例がある。READMEによると3DGS実行例はオフライン軌跡予測で、ローカル実行のシミュレーションはキネマティック更新を使い衝突物理を含まない。

## 目的・背景

- 公式READMEは、過去の観測と現在の画像・言語指示をSpatial Memoryで結び、現在の視野外にある対象への連続ナビゲーションを扱うプロジェクトと説明している。モデルカードによるとNavigation TransformerはQwen3.5-4Bを基にした改変重みを含み、空間メモリ条件付け、軌跡アダプター、構造化出力トークン、座標・姿勢・軌跡予測用ヘッドを追加している。

## 収録ファイル

- 対象のHugging FaceモデルリポジトリにはNavigation TransformerとLocal Plannerの重みが含まれる。公式READMEが案内する別のLingBot-Naviデータセットには511の実環境3Dシーンがあり、データセットカードではCC BY-NC-SA 4.0と表示される。

## 実行条件

- 公式README記載の要件はLinux x86_64、Python 3.10以上、NVIDIA GPU。レンダリングにはCUDA 12.8 ToolkitとC++コンパイラーが必要。ベンチマーク実行にはHabitat-Simのビルドなど追加条件が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、`git clone https://github.com/Robbyant/lingbot-navi.git LingBot-Navi`、`cd LingBot-Navi`、`conda create -n lingbot-navi -c conda-forge python=3.10 git -y`、`conda activate lingbot-navi`、`python install.py`。READMEによるとinstall.pyは空間メモリ例とクローズドループ評価で使う固定版lingbot-mapも導入する。README指定の`ckpts/`配下に必要なモデル重みを置く例がある。手順やダウンロードは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
