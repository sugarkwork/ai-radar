---
name: "Dia"
genre: "tts-audio"
url: "https://github.com/nari-labs/dia"
repo: "nari-labs/dia"
stars: 19449
forks: 1697
open_issues: 95
size_kb: 596
language: "Python"
created: "2025-04-19"
updated: "2025-11-19"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/replay_0x/status/2121579667412877816"]
fetched_at: "2026-12-21T08:21:18.785962+00:00"
---

# Dia

## 出来ること

- 1.6Bパラメータの音声生成モデル。話者タグによる対話生成、笑い・咳などの非言語音、音声プロンプトによる声の条件付けを公式READMEが説明している。実用性・再現性は独立検証していない。

## 目的・背景

- Nari Labsは研究・教育向けに学習済み重みと推論コードを提供する。実在人物の声の無断再現、欺瞞的なコンテンツ生成、違法・有害用途は禁止と記載。

## 依存関係

- PyTorch、CUDAを用いたGPU環境での試験を記載。初回にはDescript Audio Codecの取得が必要。uv手順ではuvが必要。

## 実行条件

- READMEではPyTorch 2.0以上、CUDA 12.6のGPUで試験。CPU対応は今後の予定と記載。作者のRTX 4090測定ではbfloat16のVRAMは約4.4GB。5000シリーズGPUにはtorch 2.8 nightlyを推奨。

対応言語: 生成言語は英語のみとREADMEに明記。（出典: https://github.com/nari-labs/dia）
日本語対応: READMEが英語生成のみと明記しており、対象版の日本語音声生成は非対応。（出典: https://github.com/nari-labs/dia）

## 最短手順

- READMEのpip手順に従い、git clone https://github.com/nari-labs/dia.git、cd dia、pip install -e . の順に実行し、python example/simple.py を起動する。対話入力は[S1]で開始し、[S1]と[S2]を交互に配置する。音声プロンプト使用時は対応する話者タグ付き書き起こしを生成文の前に置く。

## 変更履歴

- 2026-12-22: 初回登録
