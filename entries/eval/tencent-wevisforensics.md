---
name: "WeVisForensics"
genre: "eval"
url: "https://github.com/Tencent/WeVisForensics"
repo: "Tencent/WeVisForensics"
license: "unknown"
stars: 80
language: "Python"
created: "2026-11-14"
updated: "2026-11-20"
forks: 4
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 29051
archived: false
flags: ["unverified"]
risk_notes: "README記載の95.2%平均精度などはプロジェクト側が報告したベンチマーク値で、独立に再現・検証した結果ではない。添付READMEはQuick Startの途中で終わっており、後続の実行条件や依存関係の全容は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124095480393314367"]
fetched_at: "2026-12-26T11:39:24.574394+00:00"
---

# WeVisForensics

## 出来ること

- AI生成動画の検出を、investigatorが概要を見て検査対象の種類と時間区間を選び、inspectorsの報告を読んで次の検査または判定へ進む手順として構成する。READMEではinspectorsが映像の外観、物理的一貫性、常識、画面内文字、音声を扱うと説明されている。最大5ステップで判定すると記載。

## 目的・背景

- 動画全体を一括判定する代わりに、必要な手掛かりを時間区間ごとに調べるAI生成動画検出プロジェクト。README掲載の性能値はプロジェクト側の評価報告であり、独立検証済みの値ではない。

## 依存関係

- README冒頭のQuick StartではPython 3.10、conda-forgeのffmpeg、requirements.txt、編集可能モードでのパッケージ導入を示す。依存パッケージの全一覧は添付READMEの範囲から確認できない。

## 実行条件

- READMEは複数GPU構成と単一GPU構成を含む3種類のデプロイ方法があると述べているが、添付READMEが途中で切れているため、各構成の具体的な要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順：リポジトリをcloneして移動し、Python 3.10のconda環境を作成・有効化、conda-forgeからffmpegを導入、`pip install -r requirements.txt` と `pip install -e .` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
