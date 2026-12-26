---
name: "ForeSeek"
genre: "agent-framework"
url: "https://github.com/harry0021/ForeSeek"
repo: "harry0021/ForeSeek"
license: "MIT"
stars: 3
language: "Python"
created: "2026-11-17"
updated: "2026-11-25"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 27
size_kb: 3216
archived: false
flags: ["unverified"]
risk_notes: "実行・再現性は未確認。README記載の評価には動画データとローカルvLLMサーバーまたはOpenAI互換エンドポイントが必要。学習起動はRayクラスタ向けで、フレーム抽出にはffmpegが必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124276679925481513"]
fetched_at: "2026-12-26T16:51:09.046474+00:00"
---

# ForeSeek

## 出来ること

- 長尺動画から質問に関係しそうな区間を探す。動画全体を短く疎に走査して初期の区間評価と予測を作り、候補区間のフレームを追加で確認する。予測を確認できれば回答し、部分的に確認できれば範囲を狭め、見つからなければその区間の優先度を下げて別の区間へ進む。

## 目的・背景

- 長い動画の中で、質問に答える場面を効率よく見つけることを狙う手法。READMEは、期待した内容が区間内で見つからなかった場合もその結果を探索の手がかりとして保持すると説明している。性能向上の程度はREADMEの記述だけでは確認できない。

## 依存関係

- 評価ではローカルvLLMサーバーまたはOpenAI互換エンドポイントを利用する。フレーム抽出にはffmpegが必要。学習起動スクリプトはRayクラスタ向け。

## 実行条件

- READMEの例では、質問データのDATA_DIRと動画のVIDEO_ROOT*を設定し、run_gpu.shを実行する。対応データセット名としてvideomme、longvideobench、lvbench、videoholmes、mlvuが記載されている。8B重みと学習データはREADMEに記載されたHugging Face配布先から取得できる。GPU要件、各データセットの準備方法、APIキーや認証要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、PROMPTS_MODULE=prompts_v9k2、AGENT_MODULE=foresight_agent_v9k2、LOCAL=1、DATASET=videomme、VIDEO_ROOT=/path/to/videosを設定してbash run_gpu.shを実行する。DATA_DIRと動画パスは手元の評価データに合わせて設定する。

## 変更履歴

- 2026-12-26: 初回登録
