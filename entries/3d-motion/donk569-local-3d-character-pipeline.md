---
name: "local-3d-character-pipeline"
genre: "3d-motion"
url: "https://github.com/donk569/local-3d-character-pipeline"
flags: ["unverified"]
risk_notes: "実行には複数の外部コンポーネントとモデルが必要。コードはMITだが、FLUX.1 [dev] はREADME上で非商用限定、混元3Dには別の重み利用条件がある。商用利用条件は使用する重みごとに確認が必要。"
repo: "donk569/local-3d-character-pipeline"
stars: 19
forks: 2
open_issues: 0
size_kb: 3204
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133389217396892148"]
fetched_at: "2026-12-25T07:36:26.550001+00:00"
---

# local-3d-character-pipeline

## 出来ること

- ComfyUIのFluxで画像を生成し、Hunyuan3Dでメッシュ化、Blenderで人型のリギングと歩行アニメーションを処理する。最終段階で材質整理、減面、GLB出力を行う。四足・黏連体型と判定された場合はリグとアニメーションを省略する。頂点色は既定で無効。正面投影による色移りやポーズ変更時のずれがあるため、作者は白モデルをBlenderまたはSubstanceでテクスチャリングする方法を案内している。

## 目的・背景

- Windows上で生成工程をローカルにまとめ、各段階を手動確認して進める構成。段階単位の再実行・再試行と、サービス再起動時のタスク状態復元をREADMEが説明している。再実行すると後続段階の成果物は削除される。

## 依存関係

- Python仮想環境、requirements.txt、ComfyUI便携版、ComfyUI-GGUF、同梱の中国語翻訳ノード、Hunyuan3D-2、ModelScope、Blender 4.2以上を使用。FluxのGGUF重み、テキストエンコーダー、VAE、Hunyuan3Dのmini・mv重みが必要とされる。中国語長文用のopus-mt-zh-enは任意。

## 実行条件

- READMEの対象環境はWindows 10/11。作者はRTX 4060 Laptop 8GBでの実行を報告している。ディスク50GBを確保し、PyTorchのCUDA利用確認がTrueになることを求める。既定パスはD:\pipeline、D:\comfuUI、D:\ai、D:\blender。環境変数で変更できる。

対応言語: 画像生成段階の中国語プロンプト自動翻訳を記載。中国語長文用opus-mt-zh-enは任意。英語直接入力も案内されている。（出典: https://github.com/donk569/local-3d-character-pipeline）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのインストール手順に従い、リポジトリと依存環境を配置してモデル重みを所定の場所に置く。ComfyUIを起動し、プロジェクト環境で `py\Scripts\python.exe -m uvicorn app:app --host 127.0.0.1 --port 8199` を実行する。Web画面で状態表示を確認し、プロンプトを入力して各段階の確認ボタンを押す。成果物は `work\<タスクID>\` に保存され、最終GLBとマニフェストを取得できる。

## 変更履歴

- 2026-12-25: 初回登録
