---
name: "Decord"
genre: "other"
url: "https://github.com/dmlc/decord"
repo: "dmlc/decord"
license: "Apache-2.0"
stars: 2532
language: "C++"
created: "2019-01-18"
updated: "2024-07-17"
forks: 228
open_issues: 220
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20424
archived: false
flags: ["unverified"]
risk_notes: "元投稿の抜粋は複数の配信ハイライト検出ツールを紹介しているが、確認済みの対象リポジトリ Decord との関係は抜粋から確認できない。READMEのベンチマークや性能説明は作者側の記述であり、独立検証は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:24:28.921191+00:00"
---

# Decord

## 出来ること

- 動画ファイルからフレームを直接読み込み、指定インデックスのフレームや複数フレームのバッチを取得できる。動画・音声ファイルから音声サンプルを読み込み、AVReaderでは音声と動画を同時にスライスできる。VideoLoaderは多数の動画を扱う深層学習向けの読み込み機能として説明されている。

## 目的・背景

- READMEでは、深層学習の学習で一般的なランダムアクセスを扱いやすくすることを目的に挙げている。動画のシャッフル時の読み込みを改善し、画像ローダーに似た利用体験を目指すと作者が説明している。

## 依存関係

- ソースビルド手順にはCMake、FFmpeg関連の開発ライブラリ、C++ビルドツールが記載されている。Pythonバインディングの導入ではNumPyが別途必要になる場合がある。GPUデコードを有効にする場合はCUDA/NVDEC関連の設定が記載されている。

## 実行条件

- READMEに記載されたpip配布版の対応OSはLinux、macOS 10.12以降、Windowsで、PyPI版はCPUのみ。GPUアクセラレーションにはソースからのビルドが必要とされる。macOSおよびWindowsの手順には各OS固有のビルドツール要件も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pipで導入する場合は `pip install decord`。Pythonでは `from decord import VideoReader, cpu` のように読み込み、`VideoReader('video.mp4', ctx=cpu(0))` を作成して `vr.get_batch([1, 3, 5])` などでフレームを取得する。READMEにはソースビルド手順も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
