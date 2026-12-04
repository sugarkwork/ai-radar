---
name: "AIPPT"
genre: "other"
url: "https://github.com/LRriver/AIPPT"
repo: "LRriver/AIPPT"
license: "Apache-2.0"
stars: 25
language: "Python"
created: "2025-12-01"
updated: "2026-07-08"
forks: 8
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 63876
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:50:47.154203+00:00"
---

# AIPPT

## 出来ること

- 論文・文書などの資料をMarkdownに変換し、構成案とページごとのデザイン案を確認・編集してからスライドを生成する。スライド単位の再編集、履歴管理、PDF・画像ベースPPTX・編集可能なPPTXへの出力に対応するとREADMEは説明している。編集可能PPTXではOCRテキストを編集可能なテキストボックスにし、単純な線や表罫線を図形として再構成、画像要素を個別アセットに分離すると記載。編集可能出力はVLM/OCRおよび画像編集・生成プロバイダーを使用し、既定の品質ゲートで低忠実度の場合は失敗する設計とされる。

## 目的・背景

- READMEは、NotebookLMのPPT機能に比べて生成過程の可視性やスライドごとの制御を増やし、構成・デザインを確認して調整できる作業台として説明している。

## 依存関係

- README記載の構成では、Python依存関係をrequirements.txtから導入し、WebUI別起動にはNode.js/npmによるwebの依存関係導入が必要。生成機能には設定したOpenAI互換APIのモデルプロバイダーを利用する。

## 実行条件

- READMEはWebUI、フロントエンドとバックエンドの個別起動、CLIの利用方法を示している。CLI例はPythonでrequirements.txtの依存関係を導入し、config.example.yamlをconfig.yamlへコピーしてAPIキーを設定してから実行する。保存されたプロジェクトはブラウザのIndexedDBに置かれ、ブラウザ間・端末間で自動同期しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例: `pip install -r requirements.txt`、`python main.py -i doc/L9.md -n 5`。APIキーはconfig.yamlに設定する。WebUIは`./start.sh`で起動する方法も記載されている。

## 変更履歴

- 2026-12-04: 初回登録
