---
name: "mmh3"
genre: "video-gen"
url: "https://github.com/mmh3-org/mmh3"
repo: "mmh3-org/mmh3"
license: "MIT"
stars: 56
language: "Rust"
created: "2026-09-13"
updated: "2026-11-22"
forks: 20
open_issues: 0
commits_30d: 34
commit_cadence: "daily"
commits_90d: 100
size_kb: 20696
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値はREADME記載のもので、独立した実測ではない。READMEの既定動画例はDGX Sparkで1344×768・124フレームを80秒、投稿の同条件の主張と一致する。必要なバックエンド前提条件の詳細はREADME冒頭からリンクされた各セットアップ文書をここでは確認していない。モデル重みはリポジトリに含まれず、別ライセンス。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/linlin454136/status/2129085510438236583"]
fetched_at: "2026-12-06T05:34:36.695301+00:00"
---

# mmh3

## 出来ること

- 公式READMEでは、MiniMax H3による動画と音声付き動画の生成、画像の生成・編集に対応するRust推論エンジンと説明されている。動画の既定例は4ステップのFastH3を使い、サンプルプロンプトからout.mp4を生成する。README記載のベンチマークは、DGX Spark上のCUDAで1344×768・124フレームの動画が80秒。これはREADMEの報告値であり、独立実測ではない。

## 目的・背景

- READMEは、トークナイザー、Qwen3-VLテキストエンコーダー、拡散トランスフォーマー、サンプラー、VAEを含むスタンドアロンのRust推論エンジンと説明している。

## 依存関係

- モデルファイルはリポジトリに含まれず、独自のライセンスに従う。READMEは利用するバックエンドの前提条件を先に導入するよう案内し、CUDAとmacOS Metalそれぞれのセットアップ文書へリンクしている。

## 実行条件

- 公式READMEにCUDA（LinuxおよびWindows上のWSL）とmacOS Metalの案内がある。既定動画生成はリポジトリのルートで `make download-models`、続けて `make generate` を実行する。初回コマンドでモデルをmodelsへダウンロードし、ビルドと生成を行い、out.mp4を出力する。PROMPT、SEED、OUTでプロンプト、シード、出力先を変更できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の動画生成手順：
```sh
make download-models
make generate
```
モデルをダウンロードしてビルドし、既定のFastH3 4ステップでサンプルプロンプトの動画をout.mp4へ出力する。

## 変更履歴

- 2026-12-06: 初回登録
