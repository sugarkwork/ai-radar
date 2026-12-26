---
name: "OmniParser"
genre: "agent-framework"
url: "https://github.com/microsoft/OmniParser"
repo: "microsoft/OmniParser"
license: "CC-BY-4.0"
stars: 25716
language: "Jupyter Notebook"
created: "2024-09-20"
updated: "2026-11-25"
forks: 2247
open_issues: 238
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 51748
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: APIのCC-BY-4.0表示と、READMEライセンスバッジのMIT表示が一致しない。 リポジトリAPIのライセンス表示はCC-BY-4.0ですが、READMEのバッジはMITを示しています。README本文ではモデル重みに複数のライセンスがあると説明されています。リポジトリ本体の適用ライセンスは資料間で食い違うため、利用前に対象ファイルのライセンスを確認してください。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136638879213998585"]
fetched_at: "2026-12-26T15:16:07.297673+00:00"
---

# OmniParser

## 出来ること

- UIスクリーンショットを構造化された要素に解析し、画面上の領域に操作を対応付けるための情報を提供します。READMEでは、OmniToolと組み合わせてWindows 11 VMを操作する構成も紹介されています。

## 目的・背景

- 画面の視覚情報を使うGUIエージェントが、UI要素を理解して操作対象を特定しやすくするためのスクリーン解析ツールです。

## 依存関係

- README記載のセットアップではPython 3.12のconda環境を作り、requirements.txtをインストールします。モデル重みも別途取得します。

## 実行条件

- READMEにはGradioデモを `python gradio_demo.py` で起動する手順があります。OS要件の明記は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、READMEの手順でPython 3.12のconda環境を作成して依存関係をインストールします。指定されたHugging Faceのモデル重みを `weights` に取得し、`python gradio_demo.py` を実行します。

## 変更履歴

- 2026-12-26: 初回登録
