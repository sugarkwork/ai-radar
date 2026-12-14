---
name: "all-uncensored-ai"
genre: "model-serving"
url: "https://github.com/51bodila/all-uncensored-ai"
repo: "51bodila/all-uncensored-ai"
license: "MIT"
stars: 6484
language: "Python"
created: "2026-12-10"
updated: "2026-12-14"
forks: 664
open_issues: 40
commits_30d: 47
commit_cadence: "daily"
commits_90d: 47
size_kb: 5160
archived: false
flags: ["unverified"]
risk_notes: "作者記載のRTX 3060・Windows 11での測定例はあるが、独立した動作・性能検証は未実施。macOS、Linux、スマートフォンでの測定もREADMEでは未実施とされる。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:00:02.819325+00:00"
---

# all-uncensored-ai

## 出来ること

- READMEによると、PCのGPU・メモリ・空きディスクを確認し、適合するモデル候補を提示して、Ollamaとモデルを導入し、メモリに応じたコンテキスト長に調整する。利用者が選んだモデルの適合確認にも対応すると説明されている。これらはREADMEの説明であり、独立検証はしていない。

## 目的・背景

- READMEは、ローカルでモデルを選ぶ際のハードウェア適合確認やOllamaのコンテキスト長設定を簡単にする目的を説明している。オフライン利用やプライバシー上の利点はREADMEに記載された作者側の主張。

## 依存関係

- リポジトリから実行する手順ではPython 3.9以降が必要で、それ以外は不要とREADMEに記載。セットアップではOllamaを導入すると説明されている。

## 実行条件

- README記載の対応PC OSはWindows、macOS、Linux。スマートフォンはPHONE.mdの別手順として案内されている。PCでのリポジトリ実行にはPython 3.9以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) リポジトリをcloneする。2) `cd all-uncensored-ai` で移動する。3) macOS/Linuxでは `python3 uai.py`、Windowsでは `python uai.py` を実行する。インストーラーを使う場合はmacOS/Linuxで `curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash`、Windows PowerShellで `irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex` を実行する方法も記載されている。

## 変更履歴

- 2026-12-14: 初回登録
