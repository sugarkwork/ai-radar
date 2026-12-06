---
name: "h3-metal"
genre: "video-gen"
url: "https://github.com/zuiho-kai/h3-metal"
repo: "zuiho-kai/h3-metal"
license: "MIT"
stars: 20
language: "C"
created: "2026-10-27"
updated: "2026-10-28"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 7738
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/linlin454136/status/2129085510438236583"]
fetched_at: "2026-12-06T05:33:51.517139+00:00"
---

# h3-metal

## 出来ること

- READMEによると、Apple GPU上でFastH3（4-step distilled MiniMax-H3）および元の20-step H3を実行する、Metalネイティブのテキストから動画・音声を生成するエンジン。README記載の性能値は作者側の計測報告であり、独立した実測ではない。

## 目的・背景

- READMEは、テキストエンコーダー、DiT denoising、動画VAE、音声VAEをMetal上のネイティブバイナリで実行し、Pythonや推論フレームワークを介さない構成と説明している。

## 依存関係

- macOSとApple siliconが必要。MP4出力にはPATH上のFFmpegが必要。モデルとしてMiniMax-H3のHugging Face snapshotを用意する必要がある。FastH3を使う場合はFastH3のtransformerフォルダーも必要。

## 実行条件

- READMEのQuickstartはリポジトリをcloneし、make -j8でビルドして、./h3 --info -d ./MiniMax-H3を実行する手順。生成例はH3_VAE_BF16=1 ./h3 -d ./MiniMax-H3 --fasth3 -p "a red fox leaps off a mossy log at dawn" --width 768 --height 448 --frames 49 --seed 0。READMEではFastH3のtransformerフォルダーを./MiniMax-H3/FastH3-4step/transformerに配置するよう記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：git clone https://github.com/zuiho-kai/h3-metal && cd h3-metal、make -j8、./h3 --info -d ./MiniMax-H3。MiniMax-H3のHugging Face snapshotを./MiniMax-H3に配置する。FastH3生成ではFastH3のtransformerフォルダーを指定位置に配置し、READMEのFastH3コマンドを実行する。

## 変更履歴

- 2026-12-06: 初回登録
