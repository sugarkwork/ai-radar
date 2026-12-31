---
name: "ODS (Osmantic Deployment System)"
genre: "model-serving"
url: "https://github.com/Osmantic/ODS"
repo: "Osmantic/ODS"
license: "Apache-2.0"
stars: 8353
language: "Python"
created: "2026-02-09"
updated: "2026-12-24"
forks: 1181
open_issues: 905
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 100
size_kb: 145264
archived: false
flags: ["unverified"]
risk_notes: "投稿の「Linux、Mac、Windows対応」は条件付き。READMEではmacOSはApple Siliconのみ、WindowsはDocker Desktop + WSL2が必要とされる。投稿の「localhost:3000」は添付READMEの該当箇所で確認できず、画面の既定URLも取得本文では省略されている。Windowsの初期設定には空き容量40 GBが必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/0xGky/status/2138281455931600997"]
fetched_at: "2026-12-31T00:21:22.617686+00:00"
---

# ODS (Osmantic Deployment System)

## 出来ること

- 公式READMEによると、ODSはローカルAIスタックを1コマンドでセットアップし、GPUを検出して適合するモデルを選び、サービス間を接続する。Coreにはローカル推論、モデル・サービス・GPU状態などを確認するダッシュボード、チャットが含まれる。追加機能として音声、agent、workflow、RAG・検索、ComfyUIによるローカル画像生成などが案内されている。ローカル推論、保存したチャット、ファイルは自分のハードウェアに留まると説明される一方、Web検索のクエリは検索プロバイダーへ、利用を有効にしたクラウドモデルや外部連携のデータは設定先へ送られる。

## 目的・背景

- モデル提供、チャット、workflow、検索などを個別に組み立てる手間を減らし、自分のハードウェア上でプライベートなAIサーバーを構築するためのデプロイシステムとしてREADMEに説明されている。

## 依存関係

- READMEではODSにDockerとComposeが必要とされる。macOSではDocker Desktopが必要。WindowsではDocker DesktopとWSL2を使用し、インストーラーが前提条件の設定を支援する。

## 実行条件

- READMEに記載された対応条件は、WindowsがDocker Desktop + WSL2、macOSがApple Silicon（M1以降）、Linux + NVIDIAがCUDA、Linux + AMD Strix HaloがVulkan。LinuxのAMDディスクリートGPUとIntel Arcはexperimentalとされる。Windowsの初期設定には仮想化が有効であることと空きディスク容量40 GBが必要。Linux/macOS向けの掲載コマンドは開発ブランチmainを導入し、署名済みリリースではないとREADMEに明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux/macOS向け手順は `curl -fsSL https://install.osmantic.com/ods.sh | bash`。macOSではApple Silicon上でDocker Desktopを起動しておく。Windowsは通常のPowerShellからREADME掲載のブロックを実行し、管理者として起動しない。READMEは `curl ... | bash` をPowerShellで実行しないよう案内している。これらはREADMEに記載された手順であり、この候補の実機での実行確認は行っていない。

## 変更履歴

- 2026-12-31: 初回登録
