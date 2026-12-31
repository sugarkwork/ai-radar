---
name: "Onyx"
genre: "coding-agent"
url: "https://github.com/DaniSaFernandes/onyx"
repo: "DaniSaFernandes/onyx"
license: "AGPL-3.0"
stars: 4
language: "PowerShell"
created: "2026-12-29"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 4410
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・対応条件の記述は作者による説明であり、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138411457259688238"]
fetched_at: "2026-12-31T09:36:19.424060+00:00"
---

# Onyx

## 出来ること

- Windows向けのOllamaローカルAIスタジオ。モデルライブラリと量子化選択、ハードウェア検出、文書ワークスペースとWindows OCR、任意のクラウドAPI接続、画像生成、音声入力・読み上げ、モデル比較、複数ユーザー機能をREADMEで紹介。任意かつ既定で無効のPC Agentは29の組み込みツールとMCPに対応すると説明されている。これらはREADMEに記載された作者の機能説明。

## 目的・背景

- READMEでは、OllamaでチャットするためにDocker、Python仮想環境、Nodeのビルド手順やデータベースを必要とする構成を避け、Windows上でPowerShellから動かすことを目的として説明している。

## 依存関係

- README記載の基本要件はOllama、PowerShell 5.1、.NET 4.8。Docker、npm、Python環境は不要と説明されている。外部クラウドAPI、画像生成プロバイダー、PC AgentやMCPなどの任意機能には個別の接続先・設定が必要となる。

## 実行条件

- READMEはWindows 10/11を対象として明記。PowerShell 5.1、.NET 4.8、Ollamaを使用する。GPUまたはCPUのみの構成を検出すると説明されている。

対応言語: UIはREADME記載の10言語（英語、ポルトガル語〔ポルトガル・ブラジル〕、スペイン語、フランス語、ドイツ語、イタリア語、オランダ語、中国語〔簡体字〕、日本語）。（出典: https://github.com/DaniSaFernandes/onyx）
日本語対応: UIの対応言語に日本語が含まれる。AIモデルの入出力言語対応を示す記述ではない。（出典: https://github.com/DaniSaFernandes/onyx）

## 最短手順

- READMEの説明では、Windowsで付属の .bat をダブルクリックして起動する。Ollamaモデルはモデルライブラリから選択し、インストールは利用者がInstallをクリックしたときに開始される。

## 変更履歴

- 2026-12-31: 初回登録
