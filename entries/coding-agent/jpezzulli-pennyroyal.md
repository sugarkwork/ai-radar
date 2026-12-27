---
name: "Penny Royal"
genre: "coding-agent"
url: "https://github.com/jpezzulli/pennyroyal"
repo: "jpezzulli/pennyroyal"
license: "Apache-2.0"
stars: 240
language: "Python"
created: "2026-08-25"
updated: "2026-12-27"
forks: 30
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 165527
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2137041538085421115"]
fetched_at: "2026-12-27T18:05:51.069126+00:00"
---

# Penny Royal

## 出来ること

- 公式READMEによると、Penny Royalは長い会話、コーディングエージェント、ツール利用向けのSGLang派生推論エンジン。NVIDIA RTX PRO 6000 Blackwell GPU 1〜2基で、Qwen3.8 Flash-NextまたはMistral 5 Nano（LeChonk）を起動できる。READMEは画像入力、ツール利用、会話履歴のディスクキャッシュ再利用にも対応すると説明している。

## 目的・背景

- READMEでは、長いコンテキストの利用、複数リクエストの処理、再起動後の会話再開を目標として説明している。掲載されている性能値や資格試験の結果は作者側の報告であり、ここでは独立に再測定していない。

## 依存関係

- READMEが示す主な実行環境はNVIDIA RTX PRO 6000 Blackwell GPU 1〜2基。ネイティブ導入またはPenny RoyalのDockerイメージを選べる。細かな依存パッケージやバージョン条件は、提示されたREADME本文だけでは特定できない。

## 実行条件

- READMEはQwen3.8 Flash-NextとMistral 5 Nanoの2つのプロファイルを案内し、`./configure-penny --profile next` または `./configure-penny --profile lechonk` で設定を開始する手順を示している。Docker利用時は各コマンドに `--container` を追加する。詳細な起動条件はREADMEからリンクされたBUILD.md、CONFIGURE.md、RUN.md等に記載されるが、今回はそれらを確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の案内に従い、対象モデルに応じて `./configure-penny --profile next`（Flash-Next）または `./configure-penny --profile lechonk`（LeChonk）を実行する。Dockerを使う場合は `--container` を追加する。READMEは起動例として提示しており、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-27: 初回登録
