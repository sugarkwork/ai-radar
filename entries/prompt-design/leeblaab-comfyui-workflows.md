---
name: "ComfyUI-Workflows"
genre: "prompt-design"
url: "https://github.com/leeblaab/ComfyUI-Workflows"
repo: "leeblaab/ComfyUI-Workflows"
license: "unknown"
stars: 19
language: "unknown"
created: "2026-05-07"
updated: "2026-11-23"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 845
archived: false
flags: ["unverified"]
risk_notes: "作者は6,000件超のプロンプトを説明していますが、公開リポジトリの一覧ではCSV本体を確認できず、件数や現在の配布状況は未確認です。作者は一部のNSFW用CSVを公開リポジトリに含めていないと説明しています。READMEはリポジトリの表示内容で確認できず、利用に必要なカスタムノードの導入手順や対応環境は不明です。リポジトリのライセンス表示も確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124980000885764593"]
fetched_at: "2026-12-27T17:54:07Z"
---

# ComfyUI-Workflows

## 出来ること

- ComfyUIで画像生成に使うワークフローやプロンプト関連ファイルを公開。作者の投稿では、データセットをカテゴリ等で絞り込み、生成件数を指定するワークフローを説明しています。公開JSONにはCSV形式のデータセットを読み込み、列の値で絞り込むノード構成があります。

## 目的・背景

- 作者は複数の画像モデルやLoRAで同じプロンプトを試すためにデータセットとワークフローを作ったと説明しています。6,000件超のプロンプトがあるという件数は作者の申告で、公開ファイルから独立には確認できていません。

## 依存関係

- ワークフローJSONにはComfyUIの標準ノードに加え、huggingface_dataset、basic_data_handlingなどのカスタムノード識別子が含まれます。必要なノードの導入方法と依存バージョンは確認できていません。

## 実行条件

- 作者の投稿ではCSVを別途取得し、ノード内のパスを更新するよう案内されています。JSONにはWindows形式のCSVパス例とQwen系モデルファイル名がありますが、対応OS、必要モデル一式、推奨環境は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内のdataset_workflowにあるJSONをComfyUIへ読み込み、必要なカスタムノードとCSVを用意したうえで、ワークフロー内のCSVパスを利用環境に合わせて変更します。実行可能性は実機検証していません。

## 変更履歴

- 2026-12-27: 初回登録
