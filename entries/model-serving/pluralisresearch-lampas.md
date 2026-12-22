---
name: "Lampas"
genre: "model-serving"
url: "https://github.com/PluralisResearch/lampas"
repo: "PluralisResearch/lampas"
license: "Apache-2.0"
stars: 93
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
forks: 19
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 6895
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・費用・分散構成の実用性は独立に検証していません。READMEはresearch previewと明記しています。実行にはvast.aiのアカウントとクレジットが必要で、実行時にGPUを借りるため費用が発生し得ます。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134197879321362581"]
fetched_at: "2026-12-22T12:11:07.198359+00:00"
---

# Lampas

## 出来ること

- 公式READMEによると、Lampasは公開インターネット上のGPUをリング状につなぎ、各GPUにモデル層の連続した一部を割り当てて1兆超パラメータモデルを提供する構成です。READMEはDeepSeek V4 Flashの実行手順を案内しています。速度や実運用上の効果は独立検証していません。

## 目的・背景

- 大規模モデルの層を複数のGPUに分割し、ステージ間を公開インターネット経由で接続して推論するための研究プレビューとして紹介されています。

## 依存関係

- README記載のQuick startではuv、git、OpenSSH、curl、vast.aiアカウントとクレジットが必要です。vast.ai APIキーは環境変数VAST_API_KEY、または~/.config/lampas/.envに設定します。

## 実行条件

- READMEの手順はPython 3.12以降を示しています。DeepSeek V4 Flashの既定手順では7台のRTX PRO 6000を借り、異なるホストとネットワーク上の3台を残して他の4台を停止すると説明されています。実行にはGPUレンタル費用が発生し得ます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：
1. uv、git、OpenSSH、curlを用意し、vast.aiアカウントにクレジットを用意します。
2. VAST_API_KEYを環境変数として設定するか、~/.config/lampas/.envに記載し、READMEの指定どおり本人のみ読み取り可能にします（chmod 600）。
3. `uv tool install "git+https://github.com/PluralisResearch/lampas@v0.1.0#subdirectory=cli"` を実行します。
4. `lampas reproduce --dry-run` で設定確認と費用見積もりを行い、実行する場合は `lampas reproduce` を実行します。
READMEによれば、通常実行はDeepSeek V4 Flashを既定で使い、リングを停止します。手順の実用性・再現性は独立確認していません。

## 変更履歴

- 2026-12-22: 初回登録
