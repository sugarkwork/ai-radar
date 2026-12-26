---
name: "ComfyUI-Fractalbox (Fractalbox 3D)"
genre: "3d-motion"
url: "https://github.com/SKBv0/ComfyUI-Fractalbox"
flags: ["unverified"]
risk_notes: "Betaで開発中。READMEにある機能・互換条件・動作環境は作者の記載であり、独立した実機検証は未実施。記載のテスト環境はWindows 11、RTX 3090、ComfyUI 0.50、frontend 1.62.3、Chrome。"
repo: "SKBv0/ComfyUI-Fractalbox"
stars: 2
forks: 0
open_issues: 1
size_kb: 21736
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2136667568022987127"]
fetched_at: "2026-12-26T11:44:12.191864+00:00"
---

# ComfyUI-Fractalbox (Fractalbox 3D)

## 出来ること

- ComfyUI内で3Dフラクタルをレンダリングし、20種類のworld、形状・素材・照明の調整、カメラのキーフレーム、モーションレイヤーによるアニメーションを扱う。音楽を読み込んで照明や色を反応させる機能があり、IMAGE、MASK、DEPTH、NORMAL、SURFACE、AUDIOを出力できる。READMEにはブラウザーからMP4/WebMを書き出す方法も記載されている。これらはREADMEに記載された機能で、独立した動作確認はしていない。

## 目的・背景

- ComfyUI向けの3Dフラクタル制作・アニメーション用カスタムノード。READMEはBetaで、活発に開発中としている。

## 依存関係

- READMEの導入手順では、ComfyUIのPython環境で `requirements.txt` をインストールする。Windows環境では `triton-windows` を含む。CUDAが利用できる場合はTritonを使用し、利用できない場合はPyTorchへフォールバックすると記載。

## 実行条件

- Python 3.10以上。アニメーションにはNVIDIA GPUを推奨し、CPUレンダリングはDraft品質と記載。READMEのテスト環境はWindows 11、RTX 3090、ComfyUI 0.50、frontend 1.62.3、Chrome。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを `ComfyUI/custom_nodes/ComfyUI-Fractalbox` に配置する。2. そのフォルダーでComfyUIのPython環境を使い `python -m pip install -r requirements.txt` を実行する。3. ComfyUIを再起動し、ブラウザーを更新して「Fractalbox 3D」を検索する。READMEの操作例では、SciFi Megastructureを選び、Motion → LayersからEndless Diveを追加し、PathをWinding halls、SpinをVortex、Speedを1.8に設定する。

## 変更履歴

- 2026-12-26: 初回登録
