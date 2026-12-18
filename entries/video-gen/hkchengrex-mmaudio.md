---
name: "MMAudio"
genre: "video-gen"
url: "https://github.com/hkchengrex/MMAudio"
repo: "hkchengrex/MMAudio"
license: "MIT"
stars: 2421
language: "Python"
created: "2024-12-07"
updated: "2026-02-23"
forks: 291
open_issues: 14
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9456
archived: false
flags: ["unverified"]
risk_notes: "作者のREADMEではUbuntuのみでテストしたとされる。学習済みモデルの商用利用適性は保証されておらず、各学習データのライセンスにも留意が必要。README記載の性能値・生成結果は独立実測ではない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/Y0urDumble/status/2133611052323541323"]
fetched_at: "2026-12-18T14:13:37.534650+00:00"
---

# MMAudio

## 出来ること

- 動画とテキストを条件に音声を生成し、動画に同期させる。動画入力なしのテキストからの音声生成にも対応。READMEは実験的な画像からの音声生成についても説明しているが、学習対象ではないとしている。作者が挙げる制限として、人間の発話に似た不明瞭な音、背景音楽の生成、未知の概念への弱さがある。

## 目的・背景

- 動画・音声・テキストを組み合わせた学習と同期モジュールにより、動画またはテキストから音声を生成する研究実装。CVPR 2025論文に関連する。

## 依存関係

- README記載の前提はPython 3.9以上、PyTorch 2.5.1以上と対応するtorchvision・torchaudio。PyTorchは利用するGPUとドライバーに合うCUDA版を選ぶ。Miniforge環境が推奨され、PyTorchを先に導入してからリポジトリをeditable installする。

## 実行条件

- 作者はUbuntuのみでテストしたと記載。デモの既定モデルはlarge_44k_v2。作者の実験では16-bit推論時にGPUメモリ約6GBとのこと。モデルはデモ実行時に自動ダウンロードされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：1) 必要に応じてPyTorch・torchvision・torchaudioを対応するCUDA版で導入する。2) `git clone https://github.com/hkchengrex/MMAudio.git`。3) `cd MMAudio` の後、`pip install -e .`。動画から音声を生成する例は `python demo.py --duration=8 --video=<動画パス> --prompt "プロンプト"`。音声はFLAC、動画はMP4として `./output` に保存される。テキストから生成する場合は `--video` を省略する。

## 変更履歴

- 2026-12-18: 初回登録
