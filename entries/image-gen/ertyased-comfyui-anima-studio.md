---
name: "Anima Studio"
genre: "image-gen"
url: "https://github.com/ertyased/comfyui-anima-studio"
flags: ["unverified"]
risk_notes: "Scene用の重みは非商用。作者によると人物が大きく重なると融合する場合がある。ComfyUI Managerからの導入は掲載済みの場合に限る。"
repo: "ertyased/comfyui-anima-studio"
stars: 42
forks: 8
open_issues: 0
size_kb: 2340
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135644979116781839"]
fetched_at: "2026-12-23T22:02:59.995989+00:00"
---

# Anima Studio

## 出来ること

- Anima向けのComfyUI操作画面。プロンプト管理、LoRA比較、部分修正、アップスケール、キャラクターカード、TIPO・Qwen3-VL・Gemma 4によるプロンプト拡張を提供する。Sceneでは3D人形の関節・視線・肩幅、カメラ位置、人物別テキストを調整し、ポーズを保存できる。

## 目的・背景

- ComfyUI API経由で生成グラフを実行し、Animaの生成・編集を一つの画面で操作する。Sceneは複数人物の位置・大きさ・ポーズを構図に反映するための機能。

## 依存関係

- 基本構成はComfyUIとAnimaのモデル・テキストエンコーダー・VAE。onnxruntimeはbooruタグ機能に必要。SceneにはComfyUI-Anima-LLLiteと非商用のanima_regional_4335.safetensors（51 MB）が必要。各追加機能の依存関係はREADMEの一覧を参照。

## 実行条件

- ComfyUI付属環境のPythonを使用する。Animaの基本ファイルは合計約5.6 GB。Qwen3-VLは16 GB RAM環境では遅く画像モデルをメモリから押し出すと作者は説明する。Gemma 4は9 GBで12 GBカードの大部分を必要とするという。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのフォルダーをComfyUI/custom_nodesに配置する。Managerに掲載されていればそこからも導入可能。
2. ComfyUIのPythonで `python -m pip install -r requirements.txt` を実行し、ComfyUIを再起動する。
3. `/anima-studio` を開く。基本モデルが不足していればSettings → Componentsから取得する。
4. Sceneを使う場合はLLLiteノードと指定の重みを導入し、人形を配置して人物別テキストとカメラを設定する。

## 変更履歴

- 2026-12-23: 初回登録
