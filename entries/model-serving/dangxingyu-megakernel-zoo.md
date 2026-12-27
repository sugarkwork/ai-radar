---
name: "megakernel-zoo"
genre: "model-serving"
url: "https://github.com/dangxingyu/megakernel-zoo"
repo: "dangxingyu/megakernel-zoo"
license: "Apache-2.0"
stars: 74
language: "Cuda"
created: "2026-11-16"
updated: "2026-12-18"
forks: 7
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 64028
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・評価結果はリポジトリ作者の報告であり、独立した実測として確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2125075877201633701"]
fetched_at: "2026-12-27T21:23:40.688547+00:00"
---

# megakernel-zoo

## 出来ること

- READMEによると、チェックポイントとGPUアーキテクチャごとに最適化されたLLMデコード推論エンジンを提供する。OpenAI互換の completions/chat-completions API、ストリーミング、サンプリングに対応するサーバー `mkserve`、評価・ベンチマーク一式、別モデルやGPU向けに最適化を行うツールも含む。

## 目的・背景

- READMEでは、各エンジンを固定評価器に対する自律最適化実行で作成し、後から監査したと説明している。性能値や評価結果はREADMEに記載された作者側の報告。

## 依存関係

- READMEに記載された要件はPython 3.10以上、CUDA 13.x。

## 実行条件

- READMEの対応表では、H100またはB200 GPU上で指定された9モデルのエンジンを掲載。必要なGPU枚数はモデルにより1枚または4枚。記載されたエンジンはモデルごとに異なり、対応状況はREADMEのSupported models表を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startには導入・起動の手順が掲載されている。ここで提供されたREADME本文にはQuick startの具体的なコマンド部分が含まれていないため、手順の詳細は確認できない。

## 変更履歴

- 2026-12-27: 初回登録
