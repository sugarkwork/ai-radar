---
name: "MakeItTalk"
genre: "video-gen"
url: "https://github.com/adobe-research/MakeItTalk"
repo: "adobe-research/MakeItTalk"
license: "unknown"
stars: 520
language: "Jupyter Notebook"
created: "2020-09-02"
updated: "2025-08-14"
forks: 312
open_issues: 14
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23204
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立した実機検証をしていない。READMEは依存パッケージを requirements.txt としているが、その内容は今回の資料に含まれず、詳細な依存関係は未確認。ライセンスはREADMEから LICENSE.md へ案内されているが、ライセンス本文は今回の資料に含まれず未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135729639922573516"]
fetched_at: "2026-12-23T19:16:50.892228+00:00"
---

# MakeItTalk

## 出来ること

- READMEによると、1枚の顔画像と音声を入力し、話す顔の動画を生成する。音声内容は唇や周辺の動きを、話者情報は表情や頭部の動きを主に制御する。写真のほか、絵画、スケッチ、2D漫画、日本の漫画、デフォルメ画を対象とする方法が説明されている。自然な顔・絵画用と漫画顔用で実行スクリプトが分かれている。

## 目的・背景

- SIGGRAPH Asia 2020論文の実装リポジトリ。音声から顔画像の画素へ直接変換する代わりに、音声内容と話者情報を分離し、話者を考慮した顔ランドマークを中間表現としてアニメーションを生成する方式を説明している。

## 依存関係

- READMEにはPython 3.6、ffmpeg、requirements.txt に記載されたPythonパッケージが必要とある。Ubuntuで漫画顔のワーピングを行う場合は winehq-stable が必要とされ、Ubuntu 16.04、Wine 5.0.3でテストした旨が記載されている。requirements.txt の個別パッケージは確認できていない。

## 実行条件

- 自然な顔・絵画向けは、256×256に切り抜いたJPG画像とWAV音声を examples に置き、事前学習済みモデル群を examples/ckpt、事前学習済みembeddingを examples/dump に配置して `python main_end2end.py --jpg <portrait_file>` を実行する。漫画顔向けは音声を examples に置き、`python main_end2end_cartoon.py --jpg <cartoon_puppet_name_with_extension> --jpg_bg <puppet_background_with_extension>` を実行する。READMEは漫画顔画像と背景画像を同じサイズにし、背景を使う場合は顔画像を非顔領域が透明なPNGにするよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.6環境を作り、ffmpeg と `pip install -r requirements.txt` で依存関係を用意する。漫画顔のワーピングをUbuntuで使う場合はREADME記載のWine導入手順も必要。2. READMEの表にある事前学習済みモデルを `examples/ckpt` に、事前学習済みembeddingを `examples/dump` に配置する。3. 自然な顔・絵画では256×256のJPGとWAVを `examples` に置き、`python main_end2end.py --jpg <portrait_file>` を実行する。漫画顔ではWAVと顔画像・同サイズの背景画像を用意し、`python main_end2end_cartoon.py --jpg <cartoon_puppet_name_with_extension> --jpg_bg <puppet_background_with_extension>` を実行する。

## 変更履歴

- 2026-12-23: 初回登録
