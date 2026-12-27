---
name: "kuu-Strata"
genre: "model-serving"
url: "https://github.com/midokino/kuu-Strata-fork"
repo: "midokino/kuu-Strata-fork"
license: "MIT"
stars: 4
language: "C++"
created: "2026-11-18"
updated: "2026-12-16"
forks: 2
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 100
size_kb: 81872
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・品質評価は作者による単一PCでの測定で、他環境での再現性は未確認。README本文は途中までの提供のため、依存関係と実行条件の詳細は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124624974208028752"]
fetched_at: "2026-12-27T05:58:04.468290+00:00"
---

# kuu-Strata

## 出来ること

- DeepSeek-V4.1-Flashエンジンを含むStrata v0.2.12ベースの非公式フォーク。READMEは、単一の12 GB GPUと64 GB RAM向けに調整したと説明している。バイナリやインストーラーは含まず、ソースからエンジンをビルドし、このチェックアウトの`serve/server.py`をモデル設定とともに実行する構成。

## 目的・背景

- 上流Strataがv0.2.14でDeepSeek対応を削除した後も、v0.2.12のDeepSeek-V4.1-Flashエンジンを利用できるよう維持し、特定の12 GB GPU環境向けに調整することがREADMEで示されている。作者は趣味のプロジェクトで、サポートなし、Strata・Project Maya・DeepSeek・ISTA-DASLabとは無関係と記載している。

## 依存関係

- 提供されたREADME範囲では、依存関係の全容を確認できない。

## 実行条件

- READMEが掲げる対象構成は12 GB GPUと64 GB RAM。掲載測定はWindows 11、Ryzen 7 9700X、RTX 5070 12 GB、DDR5-5600 64 GB、DeepSeek-V4.1-Flash-1017 GSQ-RCO IQ2_XS (2.25 bpw)モデル、5/6 experts、DSpark drafter有効、128K context。これは作者の参照PC条件であり、他環境での動作や性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、ソースからエンジンをビルドし、このチェックアウトの`serve/server.py`をモデル設定とともに実行する。ビルド手順と参照PC向け設定の詳細はREADME内の「Building」「Settings on the reference PC」節に案内されているが、提供された本文範囲では内容を確認できない。

## 変更履歴

- 2026-12-27: 初回登録
