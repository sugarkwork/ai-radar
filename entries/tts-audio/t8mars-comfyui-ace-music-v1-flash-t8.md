---
name: "ACE Music V1 Flash for ComfyUI"
genre: "tts-audio"
url: "https://github.com/T8mars/Comfyui-ACE-Music-V1-Flash-T8"
repo: "T8mars/Comfyui-ACE-Music-V1-Flash-T8"
license: "Apache-2.0"
stars: 25
language: "Python"
created: "2026-12-12"
updated: "2026-12-19"
forks: 3
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 7877
archived: false
flags: ["unverified"]
risk_notes: "音楽生成用の重みはノードコードと別のコミュニティライセンス。任意の転譜モデルはCC BY-NC 4.0と記載されている。重みの詳細な利用条件は、ここで提供されたREADMEの記述だけでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/aiaicreate/status/2131952303272059184"]
fetched_at: "2026-12-27T05:00:58.613631+00:00"
---

# ACE Music V1 Flash for ComfyUI

## 出来ること

- READMEによると、31個のComfyUIネイティブノードでACE Music v1 Flashを利用し、テキストと歌詞からの曲生成、ABC楽譜の編集、録音からの転譜と編曲を行う。例には中文歌唱、分割生成、再開、部分的な作り直し、書き出し、LoRA関連のワークフローがある。

## 目的・背景

- ComfyUI内で音楽生成や楽譜編集、録音の転譜・編曲を行うためのノードパッケージ。READMEには26組の例示ワークフローが案内されている。

## 依存関係

- READMEの導入手順ではComfyUI自身のPython環境を使い、ノードディレクトリで `python -m pip install -r requirements.txt` を実行する。モデル重みがない場合は `python setup.py --download --precision bf16 --verify` を実行する手順もある。任意の転譜機能にはTorchと互換性のあるtorchaudioに加え、`mir_eval`、`pretty_midi`、`mido` が必要とされる。

## 実行条件

- ComfyUIを再起動してワークフローを実行する。READMEは「comfy」実行設定でComfyUIの現在のプロセスを使う方法を説明し、環境チェック用ワークフローでモデルの準備状態や実デバイスを確認するよう案内している。重みは `ComfyUI/models/ace_music_v1_flash/` に置くか、`AMF_MODELS` で所定のモデルディレクトリを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerで `ace-music-v1-flash-t8` を検索して公開者 `t8star` を確認するか、README記載のGitHubリポジトリを `ComfyUI/custom_nodes` に導入する。ComfyUIのPythonで依存関係をインストールし、必要なら重みを取得する。再起動後、例の「11 環境チェック」で状態を確認し、「01 クイック生成」でスタイルと歌詞を入力して実行する。

## 変更履歴

- 2026-12-27: 初回登録
