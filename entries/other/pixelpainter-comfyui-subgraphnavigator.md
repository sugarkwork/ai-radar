---
name: "Subgraph Navigator"
genre: "other"
url: "https://github.com/pixelpainter/comfyui-SubgraphNavigator"
repo: "pixelpainter/comfyui-SubgraphNavigator"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-11-03"
updated: "2026-11-04"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 453
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/cutetoxicguy/status/2120275319005519993"]
fetched_at: "2026-12-14T00:25:37.988055+00:00"
---

# Subgraph Navigator

## 出来ること

- ComfyUIのサイドバーから開くフローティングパネル。ワークフロー内の全Subgraphを深さに関係なくツリー表示し、選択したSubgraphへキャンバスを移動する。キャンバス上のグラフを実際の位置・サイズ・色で示すマップがあり、ドラッグでパン、スクロールでズーム、ノードのクリックで中央に移動できる。ノードのピン留め、全Subgraph内のノード検索、移動履歴の戻る・進むにも対応するとREADMEに記載。作者はクラシックキャンバスとNodes 2.0で動作すると説明している。

## 目的・背景

- 入れ子Subgraph間を移動する際に、現在のSubgraphから戻って別のSubgraphへ入り直す手間を減らすためのナビゲーションパネル。

## 依存関係

- READMEに依存関係の記載なし。

## 実行条件

- ComfyUIの拡張として使用。インストール後、ComfyUIサイドバーのTemplates直下に表示されるとREADMEに記載。OS、ComfyUIのバージョン、その他の実行条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順: ComfyUI Managerで「Subgraph Navigator」を検索してインストールするか、comfy-cliで `comfy node install comfyui-subgraphnavigator` を実行するか、リポジトリをComfyUI/custom_nodesにcloneしてComfyUIを再起動する。サイドバーの「Subgraph Navigator」をクリックしてパネルを開き、Subgraphsの行で移動する対象を選ぶ。マップはドラッグでパン、スクロールでズーム、ノードのクリックで中央に移動する。ノードの星をクリックするとピン留めでき、「Search all nodes」で検索し、結果をクリックすると該当ノードへ移動する。

## 変更履歴

- 2026-12-14: 初回登録
