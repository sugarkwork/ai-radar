---
name: "Anima Character Sheet Designer"
genre: "image-gen"
url: "https://github.com/ukr8b3g-cmyk/Anima-Character-Sheet-Designer"
repo: "ukr8b3g-cmyk/Anima-Character-Sheet-Designer"
license: "unknown"
stars: 26
language: "JavaScript"
created: "2026-11-02"
updated: "2026-12-16"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 21
size_kb: 4544
archived: false
flags: ["unverified"]
risk_notes: "リポジトリAPIではライセンスがunknown。素材・モデルの利用条件は各配布元で確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2126589403711877142"]
fetched_at: "2027-01-02T10:06:10.226717+00:00"
---

# Anima Character Sheet Designer

## 出来ること

- ComfyUI上でキャラクターの複数ビューを個別に生成し、1枚のシートにまとめるワークフローを提供する。ビューは最大13種類から選択でき、各ビューのベースプロンプトを編集できる。SnapRef v3を使う場合の参照画像設定手順もREADMEに記載されている。READMEは、参照画像と生成結果の顔・服装・色・アクセサリー・見えない面が異なる場合があると説明している。

## 目的・背景

- キャラクターの外観資料となる複数ビューのシートを、AnimaとComfyUIで作成するためのカスタムノードとワークフロー。README記載のテンプレートはWAI-ANIMA v1.0とAnima Turbo LoRA v0.2を使用する。

## 依存関係

- ComfyUIのカスタムノードとして導入し、READMEの`requirements.txt`にある不足パッケージをComfyUIのPython環境へインストールする。画像タグ付けにはCPU用`onnxruntime`またはCUDA対応の`onnxruntime-gpu`のどちらか一方が必要。元のtext/tagワークフローではSave WEBP Metaも必要。SnapRef利用時はSnapRef v3のカスタムノードとFP8 LoRAを追加する。

## 実行条件

- READMEは、Animaとサブグラフに対応する新しめのComfyUIを要求し、ローカル検証環境としてComfyUI 0.43.0 / frontend 1.57.4を記載している。PixAI TaggerまたはWD EVA02 Large v3を使う場合、選択したタグ付けモデルのファイルが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `ComfyUI/custom_nodes`で対象リポジトリをcloneする。
2. ComfyUIのPython環境で、不足する`requirements.txt`のパッケージを導入する。
3. README記載の生成モデルを所定の`ComfyUI/models`サブフォルダへ置く。SnapRefを使う場合は、SnapRef v3のファイル一式を`custom_nodes/snapref/`へ、FP8 safetensorsを`models/loras/`へ配置する。
4. ComfyUIを再起動し、`examples`内のワークフローJSONを開く。
5. ビュー、プロンプト、タグ付けや参照画像の設定を選んで実行する。READMEのテンプレート設定例はLoRA 0.7、10 steps、CFG 1.5、Euler / simple。作者はこれを開始用設定とし、全モデル・キャラクターで最適とは限らないと記載している。

## 変更履歴

- 2027-01-02: 初回登録
