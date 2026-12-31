---
name: "Video Model Compressor"
genre: "video-gen"
url: "https://github.com/JonathanColetti/Video-Model-Compressor"
repo: "JonathanColetti/Video-Model-Compressor"
license: "Apache-2.0"
stars: 11
language: "Python"
created: "2026-12-30"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 54
size_kb: 124262
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、配布されるMAGI-2モデルは非商用利用のみ。これはリポジトリのApache-2.0ライセンスとは別の条件。作者はLinuxで導入をテストし、Windowsでは未テストと記載。品質・速度の比較値はREADMEに記載された作者側の試験結果で、独立実測ではない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2138595956962808303"]
fetched_at: "2026-12-31T19:57:26.811485+00:00"
---

# Video Model Compressor

## 出来ること

- READMEでは、MAGI-2の使用頻度が低いExpertを削減して小型化し、ComfyUIから動画生成に使う手順を案内している。QTIP圧縮そのものは本ツールに含まれない。READMEにある比較では、QTIP版113 GBからExpert削減後87 GBになったと作者が報告している。

## 目的・背景

- 大容量のMoE動画モデルを小さいGPU環境で扱うことを目的とする。Expertの利用頻度を記録・順位付けし、層ごとに削減数を探索して、未使用プロンプトで出力変化を確認する手法をREADMEに説明している。

## 依存関係

- ComfyUI、NVIDIA GPU、MAGI-2用モデルを使用する。README記載の実行例はリポジトリをComfyUI/custom_nodesへcloneし、setup_magi2_lite.pyを実行する。

## 実行条件

- README記載の条件はNVIDIA GPU 8 GB、RAM 32 GB、空き容量115 GBの高速SSD。モデル等の初回ダウンロードは約109 GB。Linuxで導入テスト済み、Windowsは未テスト。配布モデルは非商用利用のみとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/JonathanColetti/Video-Model-Compressor` を実行し、`python Video-Model-Compressor/setup_magi2_lite.py` を実行する。WindowsではREADME記載の `setup_magi2_lite.bat` も利用できる。ComfyUIを再起動し、Workflow > Browse Templates > Video-Model-Compressor > magi2_lite25_t2v_8step を開いてRunする。

## 変更履歴

- 2026-12-31: 初回登録
