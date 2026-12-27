---
name: "rip-gpt-6.3-astra"
genre: "model-serving"
url: "https://github.com/STARMEXXX/rip-gpt-6.3-astra"
repo: "STARMEXXX/rip-gpt-6.3-astra"
license: "MIT"
stars: 118
language: "Python"
created: "2026-12-12"
updated: "2026-12-21"
forks: 15
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 2579
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はAstraを完全に置き換えると主張していますが、READMEはAstraそのものではないと明記しています。 READMEの性能、モデル選定、無制限・オフライン動作などの説明は作者による主張で、独立検証は未確認です。投稿の「Astraを完全に置き換える」という説明について、READMEは「is it astra? no lol」と明記しています。READMEの手順では初回にPython、Ollama、モデルを取得するため、セットアップ時にはネット接続が必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/starmexxx/status/2131832784125673599"]
fetched_at: "2026-12-27T08:07:25.416636+00:00"
---

# rip-gpt-6.3-astra

## 出来ること

- READMEによると、PCのGPU・メモリ・空きディスク容量を調べ、ハードウェアに収まるモデルと量子化を選び、Ollama経由でGGUFを取得して設定します。READMEには端末チャット、Telegram連携、コーディングエージェント連携などのコマンド例もあります。これらの機能や性能は作者の説明であり、独立検証は未確認です。

## 目的・背景

- 作者は、利用者が自分のハードウェアに合うモデル、量子化、コンテキスト設定を選びやすくする目的を説明しています。投稿の「Astraを完全に置き換える」という主張に対して、READMEは「is it astra? no lol」と記載しています。

## 依存関係

- READMEの導入説明では、未導入の場合にPythonとOllamaを取得するとしています。モデルはHugging FaceからGGUFとして取得し、READMEの図では`my-ai`を使う構成です。

## 実行条件

- READMEにはmacOS/Linux向けシェル導入例とWindows向けPowerShell導入例があります。GPU、Apple Siliconのユニファイドメモリ、またはCPUのみのRAMを基に予算を見積もる説明があります。セットアップ後のオフライン動作は作者の主張で、実用性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、macOS/Linuxでは`curl -fsSL https://raw.githubusercontent.com/STARMEXXX/rip-gpt-6.3-astra/main/install.sh | bash`、Windowsでは`irm https://raw.githubusercontent.com/STARMEXXX/rip-gpt-6.3-astra/main/install.ps1 | iex`です。作者は大きなダウンロード前に確認を求めると説明し、スクリプトを先に読む場合のリンクもREADMEに掲載しています。

## 変更履歴

- 2026-12-27: 初回登録
