---
name: "ludo-cli"
genre: "coding-agent"
url: "https://github.com/Ludo-AI/ludo-cli"
repo: "Ludo-AI/ludo-cli"
license: "MIT"
stars: 20
language: "TypeScript"
created: "2026-09-24"
updated: "2026-12-22"
forks: 3
open_issues: 0
commits_30d: 21
commit_cadence: "daily"
commits_90d: 100
size_kb: 4187
archived: false
flags: ["unverified"]
risk_notes: "投稿が挙げる `model info`、`model contact`、`asset manifest`、それらの出力内容、および v0.5.0 に36種の素材処理ツールがあるという主張は、提示されたREADME本文では確認できない。READMEは `ludo toolbox` がローカル・オフラインでアカウント、APIキー、クレジット不要と説明する一方、生成機能はログインとAPI利用を案内している。README添付本文が途中で切れているため、3Dモデル向けローカルツールの有無や依存関係・実行条件の全容は不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2136481831319216247"]
fetched_at: "2026-12-26T02:25:31.762222+00:00"
---

# ludo-cli

## 出来ること

- 公式READMEによると、`ludo toolbox` にはローカルで実行できる素材処理ツールがあり、スプライトシートや音声などに利用できる。例として、フォルダ内の音声情報取得、画像の一括スケーリング、スプライトのメトリクス取得、スプライトシートの分割・結合・フレーム編集・ループ測定、画像情報取得が記載されている。READMEの提示範囲では投稿にある3Dモデル情報取得、モデルの多視点プレビュー、アセットマニフェスト機能は確認できない。

## 目的・背景

- READMEは、必要な素材処理ツールをコマンド単位でエージェントに提示できることをCLIの利点として挙げる。また `ludo toolbox` はLudo製でない素材にも使えると説明している。

## 依存関係

- 提示されたREADME範囲では、`ludo toolbox` の具体的な依存パッケージは確認できない。

## 実行条件

- READMEは `ludo toolbox` のツールをローカル・オフラインで実行でき、アカウント、APIキー、クレジットは不要と説明している。CLIのインストール例は `npm install -g @ludoai/cli`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例：`npm install -g @ludoai/cli` の後、`ludo toolbox audio info assets/sfx` でフォルダ内の音声情報を調べる。画像の一括処理例は `ludo toolbox image scale "icons/*.png" --to 64x64`、スプライトのメトリクス取得例は `ludo toolbox sprite metrics idle.png walk.png jump.png`。これらはREADME記載の手順であり、ここで実行検証したものではない。

## 変更履歴

- 2026-12-26: 初回登録
