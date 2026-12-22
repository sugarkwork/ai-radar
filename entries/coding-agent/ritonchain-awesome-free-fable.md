---
name: "awesome-free-fable"
genre: "coding-agent"
url: "https://github.com/RitOnchain/awesome-free-fable"
repo: "RitOnchain/awesome-free-fable"
license: "unknown"
stars: 529
language: "Python"
created: "2026-12-14"
updated: "2026-12-16"
forks: 70
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1018
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134321610035282382"]
fetched_at: "2026-12-21T18:19:41.206642+00:00"
---

# awesome-free-fable

## 出来ること

- READMEによると、Qwen4-35B-A3BをベースにFable 5のコーディング・デバッグ記録400件でファインチューンしたGGUFモデルを、llama.cppでローカル実行する手順を提供しています。READMEはVS Code（Cline、Roo Code）、OpenCode、OpenAI互換アプリでの利用を案内しています。READMEはモデルをFable 5やAnthropic製品ではないコミュニティ製ファインチューンと説明し、公開ベンチマークはないとしています。

## 目的・背景

- READMEは、ローカル実行によりサブスクリプションやAPI料金が不要、レート制限なし、コードが端末外へ出ない、ダウンロード後はオフラインでも使えると説明しています。これらはREADMEの記述であり、独立した実測結果ではありません。

## 依存関係

- READMEに記載された準備物はPython、huggingface_hubの`hf`コマンド、Qwen4と`--ple`に対応する最近のllama.cppビルドです。モデルGGUFに加えてEngramテーブルのGGUFも必要と説明されています。

## 実行条件

- READMEの推奨例はQ4_K_Mモデル（22.0 GB）とQ8_0 Engramテーブル（RAM 21.8 GB）です。VRAM別の量子化候補を示し、ディスク空き容量は選択内容により約35–60 GBと案内しています。実行時は`llama-server`にモデルと`--ple`テーブルを指定し、例では`127.0.0.1:8091`で待ち受けます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Pythonを導入し、`pip install -U huggingface_hub`を実行して`hf --help`で確認、Qwen4と`--ple`に対応するllama.cppを用意することから始まります。続いて`hf download`でモデルGGUFを1つ、Engramテーブルを1つ取得し、`llama-server`に`-m`と`--ple`でそれぞれ指定して起動します。READMEには`python scripts/check.py`による機材確認や、`scripts/download.sh`・`scripts/start.sh`（WindowsではPowerShell版）を使う短縮例もあります。

## 変更履歴

- 2026-12-22: 初回登録
