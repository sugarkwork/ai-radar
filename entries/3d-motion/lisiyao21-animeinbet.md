---
name: "AnimeInbet"
genre: "3d-motion"
url: "https://github.com/lisiyao21/AnimeInbet"
repo: "lisiyao21/AnimeInbet"
license: "unknown"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "コードは非商用利用のみ。ML240データセットはCC BY-NC-SA 4.0。READMEにコードのライセンス名やOS、必要GPU等の実行条件の明記はなく、記載された依存バージョン以外での動作も不明。 GitHub APIでライセンスを確認できていません。"
stars: 374
forks: 24
open_issues: 9
size_kb: 1422
created: "2023-08-17"
updated: "2024-04-15"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137951277162119530"]
fetched_at: "2027-01-01T12:18:59.711667+00:00"
---

# AnimeInbet

## 出来ること

- 隣接する2枚の白黒線画から中間フレームを生成する。READMEでは、線画を頂点位置と接続情報を持つグラフに幾何化し、頂点対応付け、頂点再配置、グラフ融合を経て中間線画を合成する構成を説明している。

## 目的・背景

- 画像全体を照合・ワープする従来のフレーム補間では線画にぼけが生じ、細部を損ねる課題に対して、線画の疎な構造を保持する中間線画生成を目指す研究。READMEは大きな動きの場合も高品質な結果を得たと述べているが、これは著者側の説明であり独立検証ではない。

## 依存関係

- README記載の環境構築ではPython 3.8、PyTorch 1.7.0、torchvision 0.8.0、torchaudio 0.7.0、CUDA Toolkit 10.1を指定し、続けてrequirement.txtをインストールする。

## 実行条件

- READMEはconda環境の作成と依存導入、データセットおよび事前学習済み重みの配置を案内している。OS、GPU要件、必要メモリは明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、ML240データをプロジェクト直下のdataへ展開し、全体パイプラインのepoch_20.ptをexperiments/inbetweener_full/ckpt/へ配置する。プロジェクトルートで `python -u main.py --config cr_inbetweener_full.yaml --test` を実行すると、結果はinbetween_resultsへ保存される。

## 変更履歴

- 2027-01-01: 初回登録
