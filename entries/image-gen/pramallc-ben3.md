---
name: "BEN3: Background Erase Network"
genre: "image-gen"
url: "https://github.com/PramaLLC/BEN3"
repo: "PramaLLC/BEN3"
license: "unknown"
stars: 80
language: "Python"
created: "2026-12-01"
updated: "2026-12-01"
forks: 3
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 20036
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値は公開リポジトリの単体BEN3ではなく、非公開の融合ネットワークを含むMHFNet研究フレームワークの結果。商用モデルの品質向上に関する説明も、公開モデル単体では確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/studio_yebisu/status/2128035172268535977"]
fetched_at: "2026-12-02T15:42:52.452600+00:00"
---

# BEN3: Background Erase Network

## 出来ること

- 画像から前景と8-bitアルファマスクを生成し、単一画像またはバッチで推論できる。動画はバッチ処理し、透明WebMまたは背景合成済みMP4として出力する。READMEでは背景置換も用途として挙げている。

## 目的・背景

- 背景除去、前景抽出、合成、EC画像やクリエイティブ用途などを想定した画像・動画の背景除去モデル。公開版は複数候補マスクを生成して補助スコアで選択するhypothesis generatorで、商用版の融合ネットワークはリポジトリに含まれない。

## 依存関係

- Pythonパッケージ、PyTorch系のモデル実装、Pillowを利用する。動画の透明WebM出力と音声多重化にはffmpegとffprobeが必要。

## 実行条件

- READMEの例はdevice="cuda"を指定している。既定推論サイズは1024×1024。重みファイルben3.pthにDINOv3エンコーダ状態が含まれる想定で、コードはエンコーダ構造を設定から生成し、Metaのバックボーン重みを別途ダウンロードしない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install git+https://github.com/PramaLLC/BEN3.git`で導入し、`from ben3 import BEN3`、`BEN3.from_pretrained("PramaLLC/BEN3", device="cuda")`でロードする。`model.inference(Image.open("input.jpg"))`の戻り値foregroundとmaskをPNG保存する。ローカル重みを使う場合はリポジトリを取得してrequirements.txtを導入し、`BEN3("ben3.pth", device="cuda")`でロードする。

## 変更履歴

- 2026-12-04: 初回登録
