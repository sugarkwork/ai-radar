---
name: "Motion Matching & Code vs Data Driven Displacement"
genre: "3d-motion"
url: "https://github.com/orangeduck/Motion-Matching"
repo: "orangeduck/Motion-Matching"
license: "MIT"
stars: 969
language: "C++"
created: "2021-10-19"
updated: "2025-02-06"
forks: 142
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 133503
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135631497453539679"]
fetched_at: "2026-12-23T20:00:56.028028+00:00"
---

# Motion Matching & Code vs Data Driven Displacement

## 出来ること

- Motion MatchingとLearned Motion Matchingの基本的なサンプル実装を含みます。READMEによると、コードの中心は`controller.cpp`、Motion Matchingの検索処理は`database.h`です。

## 目的・背景

- リポジトリには、作者の記事にあるデモのソースコードと、論文の方式に沿った基本的な実装が含まれています。論文と完全に同一ではなく、アニメーションデータベース格納の一部最適化や、歩行と走行を区別するタグは含まれないとREADMEに記載されています。

## 依存関係

- デモのビルドにはraylibとrayguiが必要です。アニメーションデータベースを再生成する場合は、Ubisoft La Forgeのアニメーションデータセットを使います。データセットのライセンスはCC BY-NC-ND 4.0、コードはMITとREADMEに記載されています。

## 実行条件

- Windowsでは、raylibをインストールしたうえで`controller.cpp`をコンパイルします。README付属のMakefileを使う場合、既定のインストール場所と異なればパスの編集が必要です。LinuxなどではMakefileの調整が必要になる場合があります。Web版はEmscriptenをインストールし、Windowsでは`emsdk_env`の実行後に`make PLATFORM=PLATFORM_WEB`を実行します。その後`wasm-server.py`を起動し、`localhost:8080/controller.html`にアクセスする手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 通常のデモはraylibとrayguiをインストールしてから`controller.cpp`をコンパイルします。ネットワークを再学習する場合は、まず`resources`内で`train_decompressor.py`を実行します。`database.bin`と`features.bin`から`decompressor.bin`と`latent.bin`を生成した後、`train_stepper.py`と`train_projector.py`を使ってStepperとProjectorを学習し、それぞれ`stepper.bin`と`projector.bin`を出力します。再学習の実用性や再現結果は独立確認していません。

## 変更履歴

- 2026-12-23: 初回登録
