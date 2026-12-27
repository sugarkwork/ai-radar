---
name: "crazydiamond-on-ampere"
genre: "model-serving"
url: "https://github.com/Mr-Moonsilver/crazydiamond-on-ampere"
repo: "Mr-Moonsilver/crazydiamond-on-ampere"
license: "Apache-2.0"
stars: 11
language: "Python"
created: "2026-11-22"
updated: "2026-12-21"
forks: 2
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 100
size_kb: 29963
archived: false
flags: ["unverified"]
risk_notes: "README記載のスループット、同時実行数、精度、タスク成功数は作者の報告で、独立した実測結果ではありません。記載されたGPU・ホストRAM・ドライバー・モデルチェックポイント等の条件に依存し、別環境での再現性は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124700725418532927"]
fetched_at: "2026-12-27T07:52:00.143454+00:00"
---

# crazydiamond-on-ampere

## 出来ること

- READMEでは、vLLMのHiSparse connectorでKV cacheの一部をホストRAMへ移し、CUDA green contextでprefillとdecodeを並行させる構成を説明しています。Qwen3.8-Flash-Next向けは通常のvLLMにプラグインとして組み込み、Mistral 5 Nano向けはMistralのvLLM forkにパッチを加える構成です。READMEには4×RTX 3090環境での性能値も記載されていますが、これらは作者の報告で独立検証されていません。

## 目的・背景

- READMEの説明では、モデル重みをGPUに置いたままKV cacheをホストRAMへオフロードし、長い入力のprefill中も他のストリームの生成を続けることを目的としています。

## 依存関係

- README記載の構成では、vLLMのnightlyイメージ v0.35.0rc1.dev342、対象モデルのチェックポイント、Dockerを使用します。Mistral構成は追加パッチを含むMistralのforkを使用します。

## 実行条件

- Quick startの要件は4×RTX 3090、ホストRAM 128 GB以上、ローカルディスク上のモデルチェックポイントです。READMEの測定環境はAMD Threadripper PRO 3945WX、256 GB RAM、Proxmox VE 9.1上のUbuntu 24.04 LXCなどを含みます。記載の結果はこの構成やドライバー設定に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、対象構成のディレクトリ（Mistralは `mistral5/`、Qwenは `v2/`）へ移動し、付属Dockerfileでイメージをビルドします。モデルチェックポイントを `/model:ro` にマウントしてポート8000を公開し、付属の `run.sh` を実行します。両方の `run.sh` は `--dry-run` に対応するとREADMEにあります。

## 変更履歴

- 2026-12-27: 初回登録
