---
name: "ComfyUI GroovaMusic T8"
genre: "other"
url: "https://github.com/T8mars/Comfyui-GroovaMusic-T8"
repo: "T8mars/Comfyui-GroovaMusic-T8"
language: "Python"
license: "unknown"
flags: ["unverified"]
risk_notes: "コードとモデルの利用条件はNOTICE.mdを参照するよう案内されているが、その内容は今回の資料に含まれず、ライセンスと具体的な利用条件は確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 3
forks: 1
open_issues: 0
size_kb: 153
created: "2026-12-30"
updated: "2026-12-30"
archived: false
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/SlipperyGem/status/2138516074522095717"]
fetched_at: "2026-12-31T18:31:38.892697+00:00"
---

# ComfyUI GroovaMusic T8

## 出来ること

- READMEによると、曲風と分段歌词から48 kHzステレオ音声を生成するComfyUI用の5つのネイティブノード。直接歌唱するほか、ABC楽譜を先に生成してから歌唱するワークフローも用意されている。内蔵の音声プレビューと保存ノードに接続できる。

## 目的・背景

- 曲風や歌詞を入力して音楽を生成し、ComfyUIのキャンバス上でプレビューや保存まで行う構成。READMEには比較、分割デコードとモデル解放、環境・モデル検査用の例示ワークフローも記載されている。

## 依存関係

- READMEは、ComfyUIの既存PythonとPyTorchを再利用し、requirements.txtをComfyUIのPythonでインストールする手順を示す。TorchやTransformersの置き換え、FlashAttentionの追加インストールは不要との記載。GroovaMusic Producerの重みが別途必要で、約12.4 GBのディスク容量が必要とされる。

## 実行条件

- README記載の条件は、V3対応ComfyUI、Python 3.10以上、PyTorch SDPA。CUDA経路にはネイティブBF16対応のNVIDIA機器が必要で、CPUは短時間の確認向け。モデル重みを指定のディレクトリに配置し、初回生成時に各ファイルのSHA-256を検証する。READMEは本機での非商用学術研究に限定すると記載し、商用利用や生成サービス提供などを禁止している。具体条件はNOTICE.md未確認のため不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesのノードZIPを解凍してComfyUI/custom_nodes/に配置する。2. ComfyUIのPythonでノードのrequirements.txtをインストールする。3. Producerの重みをREADME記載のComfyUI/models/GroovaMusic/構成に配置する。4. ComfyUIを再起動し、まず「05 環境とモデル検査」ワークフローを実行してから、「01 中文短歌」などの例を開く。

## 変更履歴

- 2026-12-31: 初回登録
