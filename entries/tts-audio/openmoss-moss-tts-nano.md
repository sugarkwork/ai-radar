---
name: "MOSS-TTS-Nano"
genre: "tts-audio"
url: "https://github.com/OpenMOSS/MOSS-TTS-Nano"
repo: "OpenMOSS/MOSS-TTS-Nano"
license: "Apache-2.0"
stars: 4793
language: "Python"
created: "2026-04-10"
updated: "2026-11-28"
forks: 591
open_issues: 32
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 59670
archived: false
flags: ["unverified"]
risk_notes: "投稿者の実行時間や生成結果は独立確認していない。READMEの添付範囲にはQuickstartの途中までしか含まれず、具体的なコマンド、依存関係、実行条件、ONNX版の詳細は確認できない。投稿者はONNX版について、PyTorchをimportするコードがあり依存関係一式の導入が必要と述べているが、READMEはONNX CPU版を推論時にPyTorch依存なしと説明しており、投稿者の指摘との版・経路の違いは確認できない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NkaNkOMG/status/2132715741489348650"]
fetched_at: "2026-12-15T11:42:56.205400+00:00"
---

# MOSS-TTS-Nano

## 出来ること

- 公式READMEは、MOSS-TTS-Nanoを0.1Bパラメータの多言語音声生成モデルと説明し、音声クローニング、ストリーミング生成、48 kHz・2チャンネル出力を機能として挙げています。CPUでの利用とローカルデモにも対応するとしています。

## 目的・背景

- 公式READMEによると、小規模な構成で低遅延の音声生成を目指し、音声トークナイザーとLLMによる自己回帰型パイプラインを採用しています。リアルタイム用途に適した品質との説明は開発者による評価です。

## 依存関係

- 添付されたREADME範囲では依存関係一覧を確認できません。READMEはPython 3.12のConda環境作成と編集可能モードでの導入を案内し、モデルと音声トークナイザーの既定の取得元を記載しています。

## 実行条件

- READMEはGPUなしのCPU実行を可能と説明し、ストリーミング生成は4コアCPUで動作すると記載しています。必要なメモリや具体的なCPU要件は添付範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 公式READMEは対応言語の1つとして日本語（ja）を記載。（出典: https://github.com/OpenMOSS/MOSS-TTS-Nano）

## 最短手順

- 添付READMEのQuickstartはConda環境作成例として `conda create -n moss-tts-nano python=3.12 -y` と環境有効化の開始を示していますが、その後の導入・生成コマンドは取得範囲に含まれていません。

## 変更履歴

- 2026-12-15: 初回登録
