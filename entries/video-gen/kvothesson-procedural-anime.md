---
name: "procedural-anime"
genre: "video-gen"
url: "https://github.com/kvothesson/procedural-anime"
repo: "kvothesson/procedural-anime"
license: "MIT"
stars: 2
language: "Python"
created: "2026-10-11"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 4359
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yeemio/status/2138143388700664244"]
fetched_at: "2027-01-01T18:13:51.613388+00:00"
---

# procedural-anime

## 出来ること

- BlenderをPythonから動かしてアニメ調の縦型短編映像を制作する。ショット設定はJSONで管理し、シーン生成、2D合成、ショット編集と音声ミックスを行う構成。READMEには、6ショットの作例、機械仕掛けの作例、ドラフト・単一フレーム描画モードが記載されている。

## 目的・背景

- 映像のショット設定や演出を差分管理・継承・生成できるテキストファイルとして扱い、コード主体で映像と音響を制作するプロジェクト。READMEでは、リアルタイム用途ではなく短編やカットシーン向けと説明している。

## 依存関係

- README記載の要件はBlender 5.2、Python 3.13、PATH上のffmpeg。依存パッケージは `requirements.txt` からインストールする手順が示されている。

## 実行条件

- READMEではWindowsのみで開発・テストしたと記載。Blenderが見つからない場合は `BLENDER` 環境変数に実行ファイルのパスを設定する。描画は事前レンダリング方式で、READMEの目安では控えめな2 GB GPUで1フレーム約2秒。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `pip install -r requirements.txt` を実行。試し描画は `python motor/render.py episodios/nodo_404 06_apagon --frames 1 40 66 --draft`、ショット全体の描画は `python motor/render.py episodios/nodo_404 06_apagon`。音源生成後、`python motor/montaje.py episodios/nodo_404` で最終映像を組み立てる。

## 変更履歴

- 2027-01-01: 初回登録
