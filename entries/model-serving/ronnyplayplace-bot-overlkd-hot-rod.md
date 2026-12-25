---
name: "HOT ROD Development Preview"
genre: "model-serving"
url: "https://github.com/ronnyplayplace-bot/overlkd-hot-rod"
flags: ["unverified"]
risk_notes: "ライセンスは取得済みメタデータでは不明。コード・モデルの利用条件は別途確認が必要。Windowsは非対応。性能値は作者の報告で、長文やサンプリング時の性能には未評価の部分がある。 GitHub APIでライセンスを確認できていません。"
repo: "ronnyplayplace-bot/overlkd-hot-rod"
stars: 7
forks: 2
open_issues: 2
size_kb: 3680
language: "C++"
created: "2026-12-09"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2133376511034155061"]
fetched_at: "2026-12-25T07:49:13.544195+00:00"
---

# HOT ROD Development Preview

## 出来ること

- AMD BC-250上でVulkanを使いHOTROD-CODER v2 Largeをローカル実行する構成。Piクライアントはソース行の引用とスクリーンショット処理に対応するとREADMEに記載されている。ベンチマーク集計と投機的デコードの検証用ツールも公開されている。

## 目的・背景

- OVERLKD Studioは再利用したBC-250をコーディングや試作に活用する目的で開発している。v1.4.2ではPi向けローカルブラウザツールを追加。作者は短いgreedy decode試験で適応幅3–4が固定幅3より8.60%高速だったと報告している。

## 依存関係

- エンジンにはLinuxと動作するVulkanドライバーが必要。BC-250の検証環境はMesa RADV、NVMeストレージ。ベンチマーク集計キットはPython 3.10以上と標準ライブラリを使用する。

## 実行条件

- READMEでは16 GB BC-250でv2 Largeを実行する構成を説明。NVIDIA Linux Vulkanは動作するが未最適化、Windowsは非対応。集計キットは通常のコンピューターでオフライン実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのbenchmark-kitリンクからファイルを参照するか、ベンチマークキットを取得して展開する。2. 展開先でターミナルを開き、`python summarize.py runs.csv` を実行する。3. 個別速度、生成量で重み付けした集約スループット、対応するベースラインとの差を確認する。エンジンの導入手順はINSTALL.mdへのリンクがある。

## 変更履歴

- 2026-12-25: 初回登録
