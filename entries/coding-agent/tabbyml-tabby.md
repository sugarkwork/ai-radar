---
name: "Tabby"
genre: "coding-agent"
url: "https://github.com/TabbyML/tabby"
repo: "TabbyML/tabby"
license: "unknown"
stars: 33947
language: "Rust"
created: "2023-03-16"
updated: "2026-06-30"
forks: 1799
open_issues: 350
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 109305
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスを確認できず、測定値もunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/DivyanshT91162/status/2126368509110477019"]
fetched_at: "2026-11-28T23:36:24.529455+00:00"
---

# Tabby

## 出来ること

- 自己ホスト型のAIコーディング支援を提供し、IDE拡張やOpenAPIインターフェースを通じて利用できます。READMEは、データベース管理システムやクラウドサービスを必要としない構成と、一般向けGPUのサポートを紹介しています。

## 目的・背景

- GitHub Copilotに代わるオープンソースかつオンプレミスで利用可能なコーディング支援を目指すとREADMEに記載されています。

## 依存関係

- READMEのDocker起動例ではDockerとGPUオプションを使用します。追加の依存関係は利用形態や設定により異なる可能性があり、ここに提示されたREADMEだけでは網羅的に確認できません。

## 実行条件

- READMEには、Dockerでサーバーを起動する例として、ポート8080の公開、データ用ボリューム、CUDAデバイス、StarCoder-1BおよびQwen2-1.5B-Instructの指定があります。GPUの詳細要件や各モデルの利用条件は、提示されたREADME抜粋だけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `docker run -it --gpus all -p 8080:8080 -v $HOME/.tabby:/data tabbyml/tabby serve --model StarCoder-1B --device cuda --chat-model Qwen2-1.5B-Instruct`。追加オプションはREADMEからリンクされているドキュメントを参照してください。

## 変更履歴

- 2026-12-04: 初回登録
