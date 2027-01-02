---
name: "comfyui-gmicloud"
genre: "video-gen"
url: "https://github.com/Ashish-Soni08/comfyui-gmicloud"
repo: "Ashish-Soni08/comfyui-gmicloud"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-30"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 134
archived: false
flags: ["unverified"]
risk_notes: "GMI Cloudの機能・対応モデル・V1/V3互換性およびREADME記載のオフラインテスト結果は、添付READMEの記述として確認したもので、独立した動作確認はしていない。GMI Cloudの利用料金や各機能の利用条件は添付READMEから確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ashish_Soni08/status/2138743310508318840"]
fetched_at: "2027-01-02T00:52:59.847749+00:00"
---

# comfyui-gmicloud

## 出来ること

- READMEによると、GMI Cloud APIをComfyUIのノードから利用し、画像生成、テキストからの動画生成、画像からの動画生成、音声合成、LLMによるプロンプト拡張を行える。画像からの動画生成ではComfyUIのIMAGE入力をアップロードする手順が記載されている。V3ではVIDEO出力、V1ではローカルMP4パスを返すと説明されている。

## 目的・背景

- GMI Cloudの画像・動画・音声・LLM機能を、単一のGMI_API_KEYでComfyUIグラフから利用するカスタムノード集としてREADMEに記載されている。

## 依存関係

- READMEの手動インストール手順ではComfyUIのcustom_nodesへリポジトリをcloneし、requirements.txtをpipでインストールする。開発用のeditable installはPython仮想環境とpip install -e ".[dev]"を案内。

## 実行条件

- READMEではGMI_API_KEYをComfyUI実行環境に設定し、ComfyUIを再起動して利用する手順を案内。GMI_ORG_IDは任意。ComfyUI V3とV1をサポートすると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: ComfyUI Registryからcomfyui-gmicloudをインストールするか、custom_nodesへcloneしてrequirements.txtをインストールする。GMI Cloud ConsoleでAPIキーを作成し、ComfyUIの実行環境にGMI_API_KEYを設定して再起動する。その後workflows/内のスターターグラフをComfyUIで読み込む。

## 変更履歴

- 2027-01-02: 初回登録
