---
name: "ComfyUI-DepthPro2"
genre: "3d-motion"
url: "https://github.com/StanShumsky/ComfyUI-DepthPro2"
repo: "StanShumsky/ComfyUI-DepthPro2"
license: "Apache-2.0"
stars: 26
language: "Python"
created: "2026-11-20"
updated: "2026-11-26"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 28
size_kb: 300
archived: false
flags: ["unverified"]
risk_notes: "READMEの入力は末尾が途中で切れており、後半の記載は確認できない。依存関係の詳細、実行条件の一部、ライセンスの適用範囲は添付内容だけでは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/wildmindai/status/2124163360363098141"]
fetched_at: "2026-12-26T15:18:16.475721+00:00"
---

# ComfyUI-DepthPro2

## 出来ること

- READMEによると、Depth Pro 2を使って単画像または動画フレーム群のメートル単位の単眼深度を推定するComfyUIノード群。推定焦点距離または既知の焦点距離の指定、深度のカラー表示、カメラ空間位置パスの生成、16-bit PNG・float深度・PLYの保存などを提供すると説明されている。機能・品質は作者のREADME記載であり、独立検証済みではない。

## 目的・背景

- READMEは、Depth Pro 2がComfyUI標準のUNET/CLIP/VAEローダーに含まれないアーキテクチャであるため、専用ローダーと省メモリ形式を用意したと説明している。

## 依存関係

- READMEは`requirements.txt`のインストールを案内しているが、添付本文が途中で切れているため依存パッケージの詳細は確認できない。

## 実行条件

- README記載の条件は、既存のComfyUI環境、Python 3.9以上、ComfyUI API 0.11.0以上。CUDA・MPS・CPUを選択できると説明されている。実際の動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、ComfyUIの`custom_nodes`にリポジトリをcloneし、`pip install -r ComfyUI-DepthPro2/requirements.txt`を実行してComfyUIを再起動する。例の画像または動画を`ComfyUI/input/`に置き、付属ワークフローを開いてLoaderのプリセットを選ぶ。焦点距離は既知値を指定するか、推定を有効にして自動推定を使い、Queueを実行する。重みは初回利用時にHugging Faceから取得されるとREADMEに記載されている。

## 変更履歴

- 2026-12-26: 初回登録
