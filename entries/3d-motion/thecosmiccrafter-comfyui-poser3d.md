---
name: "ComfyUI-Poser3D"
genre: "3d-motion"
url: "https://github.com/theCosmicCrafter/ComfyUI-Poser3D"
repo: "theCosmicCrafter/ComfyUI-Poser3D"
flags: ["unverified"]
risk_notes: "READMEではbetaとされ、記載された検証は作者によるローカル検証。独立した動作確認ではない。ワークフローテンプレートは外部モデルや第三者製ComfyUIノードに依存し、利用環境での検証が必要とREADMEに記載されている。"
stars: 16
forks: 3
open_issues: 0
size_kb: 6092
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 37
commits_90d: 37
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/NO8D_2026/status/2134214691299692842"]
fetched_at: "2026-12-20T07:24:17.147901+00:00"
---

# ComfyUI-Poser3D

## 出来ること

- ComfyUI内の3Dエディターで複数キャラクターの配置・ポーズ・向きを設定し、OpenPose、depth、normal、shaded mesh、color ID、mask、keypoint、metadataを出力する。READMEによると、組み込みマネキンは0〜4体で、GLB/GLTF/FBX/OBJモデルも読み込める。これらの機能説明はREADMEに基づく。

## 目的・背景

- READMEは、画像からポーズ検出器にシーンを推定させる代わりに、3Dシーン上で人数・ポーズ・配置・向きを指定し、同じカメラと寸法に揃えた制御出力を作るツールとして説明している。混雑時の人物の欠落や、骨格とdepth・maskのずれを避ける用途を掲げているが、効果の独立実測は確認していない。

## 依存関係

- READMEでは、通常はComfyUIが提供するPython、PyTorch、NumPy、Pillowを使うため、別途Pythonパッケージのインストールは不要としている。テンプレートワークフローには外部モデルや第三者製ComfyUIノードが必要な場合がある。

## 実行条件

- README記載の要件は、V3 node API（`io.ComfyNode` / `comfy_entrypoint`）に対応した現行ComfyUI、ComfyUI環境が対応するPython、WebGL対応ブラウザー。Pythonノードの変更後はComfyUIの再起動が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUIの`custom_nodes`内へ`Poser3D`としてcloneまたはコピーする。
2. ComfyUIを再起動し、`3D/Pose`カテゴリから`3D Poser`ノードを追加する。
3. エディターで解像度と人数を選び、キャラクターを選択してポーズを設定する。`Move object`で配置し、`Facing / yaw`で向きを調整する。
4. `workflows/`のJSONをComfyUIへ読み込むか、出力を手動で接続する。
5. `Send + Run`でシーンを送信して実行する。READMEでは、再起動後や解像度変更後はシーンを再送するよう説明している。

## 変更履歴

- 2026-12-20: 初回登録
