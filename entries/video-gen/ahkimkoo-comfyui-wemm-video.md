---
name: "ComfyUI-WeMM-Video"
genre: "video-gen"
url: "https://github.com/ahkimkoo/ComfyUI-WeMM-Video"
repo: "ahkimkoo/ComfyUI-WeMM-Video"
license: "unknown"
stars: 1
language: "Python"
created: "2026-12-08"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 30
size_kb: 553
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載内容を確認したが、実機での動作や記載された性能効果は独立検証していない。リポジトリのライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2130278280859394234"]
fetched_at: "2027-01-01T23:45:37.255858+00:00"
---

# ComfyUI-WeMM-Video

## 出来ること

- ComfyUIのカスタムノードとしてTencent WeMM-Videoを呼び出し、テキスト、画像、音声、動画を組み合わせて入力し、モデルの回答をtext出力、推論過程をthinking出力として返す。READMEには動画説明や音声からのタグ・歌詞抽出のワークフロー例がある。利用可能なモデル形式はBF16、FP8、GGUF。

## 目的・背景

- ComfyUI上でWeMM-Videoのオムニモーダル推論を使い、入力プロンプトと任意のメディアから回答を得るためのカスタムノード。

## 依存関係

- README記載のPython依存関係は `requirements.txt` からComfyUIの仮想環境へ導入する。GGUF利用時はTencent/WeMM-Videoリポジトリから `wemm-native` をビルドする。高速化用の `fla-core` と `causal-conv1d` は任意。

## 実行条件

- ComfyUIの `custom_nodes` へcloneするかComfy RegistryまたはComfyUI-Managerから導入し、依存関係を導入後にComfyUIを再起動する。BF16/FP8はモデルに見合うVRAMを持つCUDA対応GPUが必要。GGUFは `wemm-native` を使用し、CPUまたはGPUで実行できる。モデルは初回使用時にHugging Faceから自動取得される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIの `custom_nodes` で `git clone https://github.com/ahkimkoo/ComfyUI-WeMM-Video.git` を実行し、ComfyUI仮想環境で `pip install -r ComfyUI-WeMM-Video/requirements.txt` を実行して再起動する。`WeMM-Video → WeMM-Video Inference` ノードを配置し、モデルとプロンプトを設定して任意の画像・音声・動画を接続する。GGUFを使う場合はTencent/WeMM-Videoの `native/build.py` でrunnerをビルドし、PATHまたは `WEMM_NATIVE_BIN` で指定する。

## 変更履歴

- 2027-01-02: 初回登録
