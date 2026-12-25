---
name: "PromptMaker"
genre: "prompt-design"
url: "https://github.com/Kisahime/promptmaker"
repo: "Kisahime/promptmaker"
stars: 14
forks: 2
open_issues: 0
size_kb: 56789
language: "Python"
created: "2026-10-25"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 100
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2123341488335487207"]
fetched_at: "2026-12-25T00:58:55.107009+00:00"
---

# PromptMaker

## 出来ること

- 画像モデル別のプロンプト整形、800のプリセット、ローカルLLMとの対話、スコアリング、LoRA選択、A/B比較、X/Y/Zグリッドを提供するとREADMEは説明する。Forge / AUTOMATIC1111、ComfyUIへの生成連携やPNGメタデータからのRemixにも対応するとしている。

## 目的・背景

- 画像生成モデルごとにプロンプトを組み立て、比較・調整するためのローカルデスクトップアプリ。READMEによると、FLUX.2、SDXL、Pony、Illustrious、Midjourney V7、GPT Imageなどを対象にする。

## 依存関係

- AI機能は任意。READMEはOllama、LM Studio、llama.cpp、KoboldCpp、vLLM、OpenAI互換サーバーおよび任意のクラウドプロバイダーを挙げる。画像生成連携にはForge / AUTOMATIC1111またはComfyUIを使用する。

## 実行条件

- Windows向けにinstall.batとrun.batを案内している。macOS / LinuxにもInstall節から案内がある。作者は8 GB GPUで構築・テストしたと記載する。最低必要VRAMとしての保証はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは公式リポジトリをダウンロードまたはcloneし、install.batを実行する。続いてrun.batで起動する。

## 変更履歴

- 2026-12-25: 初回登録
