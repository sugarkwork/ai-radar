---
name: "Anime2Sketch"
genre: "image-gen"
url: "https://github.com/Mukosame/Anime2Sketch"
repo: "Mukosame/Anime2Sketch"
license: "MIT"
stars: 2159
language: "Python"
created: "2021-04-09"
updated: "2026-10-18"
forks: 172
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 17667
archived: false
flags: ["unverified"]
risk_notes: "README記載のGoogle Drive上の重みの現在の入手可否は未確認です。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:24:01.999950+00:00"
---

# Anime2Sketch

## 出来ること

- 公式READMEは、イラスト、アニメアート、漫画の画像からスケッチ（線画）を抽出するツールと説明しています。READMEには作例画像も掲載されていますが、ここでは作者の説明と作例の掲載を記録するもので、独立した品質評価ではありません。

## 目的・背景

- READMEによると、このリポジトリにはAnime2Sketchのテストコードと学習済み重みが含まれ、論文「Adversarial Open Domain Adaptation for Sketch-to-Photo Synthesis」に基づくアプリケーションです。

## 依存関係

- READMEが挙げる前提はPython 3、Pillow、PyTorchです。Python環境にはAnacondaの利用を推奨し、GPU利用時はNVIDIA GPUとCUDA CuDNNを記載しています。依存パッケージのインストール手順は `pip install -r requirements.txt` です。

## 実行条件

- READMEはLinux、macOS、Dockerを前提環境として挙げています。入力画像はメモリ制限に応じて `load_size` でリサイズし、既定値として512×512を説明しています。GPUなしでDockerを使う場合は、README記載のとおりDockerfileのCMDとMakefileのdocker-runからGPUオプションを外す必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリの依存パッケージを `pip install -r requirements.txt` でインストールします。
2. README記載のGoogle Driveから学習済み重みを取得し、`weights/` に配置します。
3. 例として `python3 test.py --dataroot test_samples/madoka.jpg --load_size 512 --output_dir results/` を実行します。READMEには入力にファイルまたはディレクトリを指定できるとあります。

## 変更履歴

- 2026-12-20: 初回登録
