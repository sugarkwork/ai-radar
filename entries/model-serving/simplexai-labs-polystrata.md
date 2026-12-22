---
name: "PolyStrata"
genre: "model-serving"
url: "https://github.com/simplexai-labs/PolyStrata"
flags: ["unverified"]
risk_notes: "性能値は作者の報告。元投稿のQwen4 68 tok/sに対しREADMEは最大72 tok/sを記載しており、測定条件の一致は不明。"
repo: "simplexai-labs/PolyStrata"
stars: 3003
forks: 411
open_issues: 116
size_kb: 140446
language: "C++"
created: "2026-10-06"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134471292174958975"]
fetched_at: "2026-12-21T11:05:50.025668+00:00"
---

# PolyStrata

## 出来ること

- PC上で大規模AIモデルを動かし、チャット、コード生成、アプリやコーディングエージェントとの連携に利用できると作者は説明している。モデルによって画像入力にも対応する。

## 目的・背景

- Strataを基盤に、通常はサーバーを必要とするモデルを個人のPCで動かすための推論エンジン。作者によれば処理はPC内で完結する。

## 依存関係

- GPUとメモリの要件はモデルとエンジンによって異なる。Qwen4はstrata-polyを使用し、量子化済みGGUFを利用する。

## 実行条件

- Qwen4はWindows/LinuxのCUDA・HIP、macOS Apple SiliconのMetalに対応するとREADMEに記載。AMD HIPの実機確認は保留。Qwen3.8-Flash-Nextは12GB以上のNVIDIAまたはAMD GPUが必要。GLM 5.3 FlashとDeepSeek V4 FlashはLinux向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの対応モデル一覧でGPU・RAMに合うモデルを選び、各モデルのリンク先で量子化サイズと設定を確認する。サーバー起動後のモデル切り替えはdocs/BACKENDS.mdのChanging the modelを参照。添付範囲には具体的なインストールコマンドの記載がない。

## 変更履歴

- 2026-12-22: 初回登録
