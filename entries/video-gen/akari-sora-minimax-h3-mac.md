---
name: "MiniMax-H3 for Mac"
genre: "video-gen"
url: "https://github.com/akari-sora/minimax-h3-mac"
repo: "akari-sora/minimax-h3-mac"
license: "Apache-2.0"
stars: 4
language: "Python"
created: "2026-12-17"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 37372
archived: false
flags: ["unverified"]
risk_notes: "モデル重みにはコードと別のMiniMax H3 Community Licenseが適用され、対象地域に制限があり、公開するAI生成メディアには開示が必要とREADMEに記載。高速経路はロスありで、同じseedでも標準経路と異なる動画になる。READMEのベンチマークはM6 24 GBとM5 Ultra 256 GBに限られ、M1〜M4および24 GB未満のMacの比較値はない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2136086141191193019"]
fetched_at: "2026-12-24T15:36:10.537443+00:00"
---

# MiniMax-H3 for Mac

## 出来ること

- Apple Silicon上でMiniMax H3をローカル実行し、ステレオ音声付き動画を生成する。READMEには、キーフレーム、参照画像、音声生成、リップシンク、画像生成・編集の案内がある。高速経路は任意選択の2段階pDMD方式で、INT8およびW8A8重みを使い、標準経路に対してロスがあると説明されている。

## 目的・背景

- Argus-AiTeam版を基にしたfork。READMEによると、上流のキーフレームモードを24 GBで実行できるよう修正し、高速経路や参照入力、音声ライン、録音へのリップシンク、P-Image-OSS画像機能を追加している。

## 依存関係

- READMEのクイックスタートではPython 3.12、requirements.txt、huggingface_hub、ffmpegを使用する。モデル重みはリポジトリに含まれず、別途ライセンスに同意して取得する手順が案内されている。

## 実行条件

- Apple Silicon Mac向け。高速経路のダウンロード量は約117 GBに加え、ローカルで構築する2つのストアが必要とREADMEに記載。メモリ使用量は24 GB機で測定され、高速経路のピークは約10 GB（6 GBのバッファキャッシュを除くと6.1 GB）。READMEはM1〜M4および24 GB未満のMacについて比較タイミングがないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、`mac-m6`ブランチをcloneし、Python 3.12の仮想環境を作成してrequirements.txtとhuggingface_hubをインストール、ffmpegを導入する。次にモデルライセンスへ同意して重みを取得し、2つのストアを構築した後、`python scripts/generate.py "$(cat examples/int8-turbo-768x448/prompt.txt)" --preset fast-24gb --output out/fox-fast.mp4`を実行する。

## 変更履歴

- 2026-12-24: 初回登録
