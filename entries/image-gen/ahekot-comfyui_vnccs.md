---
name: "ComfyUI_VNCCS"
genre: "image-gen"
url: "https://github.com/AHEKOT/ComfyUI_VNCCS"
repo: "AHEKOT/ComfyUI_VNCCS"
license: "MIT"
stars: 1862
language: "JavaScript"
created: "2025-09-27"
updated: "2026-12-16"
forks: 125
open_issues: 3
commits_30d: 28
commit_cadence: "daily"
commits_90d: 100
size_kb: 372601
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはCharacter Creatorのスタイル設定の説明途中で終わっており、後続機能の詳細は確認できません。READMEは特定の生成モデルについて品質や速度などを推薦・評価していますが、独立した実測ではありません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125597880417227076"]
fetched_at: "2026-12-28T22:28:24.081228+00:00"
---

# ComfyUI_VNCCS

## 出来ること

- READMEでは、キャラクター、背景、CGを一貫した制作パイプラインで作り、キャラクターのスプライト、ポーズ、衣装、表情を整理してシーンにまとめられると説明されています。Character Creator V2には、人種・肌色・体型・顔・髪・目などのプリセット選択と、自然言語の説明から設定を埋めるCharacter Wizardが記載されています。スタイルライブラリからスタイルを選んでプレビューを生成する手順もあります。これらはREADME上の機能説明で、独立実測ではありません。

## 目的・背景

- READMEは、複数画像で同じ外見の独自キャラクターを作る難しさを挙げ、最初のスプライトからシーンまで段階的に制作する目的を説明しています。

## 依存関係

- READMEの手動導入手順では、ComfyUIと、ComfyUIを起動するPython環境での`python -m pip install -r requirements.txt`を案内しています。Character Wizard、Analyze Captions、Clothes WizardはComfyUIのテキスト生成を利用し、既存のQwen Image 2.1 text encoderを再利用できる場合があると記載されています。fallback modelが必要な場合、初回実行時に`Qwen3.5-4B_int8_convrot.safetensors`をComfyUIのtext encodersへダウンロードすると説明されています。

## 実行条件

- READMEは、ComfyUI-Managerからの導入または`ComfyUI/custom_nodes/vnccs/`への手動配置を案内しています。手動導入後は同ディレクトリで依存関係をインストールしてComfyUIを起動します。ワークフローで不足ノードが報告された場合はComfyUI-Managerで不足ノードを導入し、Pose ManagerとCG CreatorにはVNCCS-Utilsをインストールまたは有効化して再起動するよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入手順: 1. リポジトリを`ComfyUI/custom_nodes/`から`vnccs`としてcloneする（またはダウンロードしたノードを同ディレクトリへ展開）。2. `ComfyUI/custom_nodes/vnccs/`でComfyUI起動用Pythonを使い`python -m pip install -r requirements.txt`を実行する。3. ComfyUIを起動して同梱ワークフローを開く。不足ノードがあればComfyUI-Managerから導入する。Character Creator V2では新規キャラクターを作成し、説明文またはプリセット、あるいはCharacter Wizardを使って設定する。

## 変更履歴

- 2026-12-28: 初回登録
