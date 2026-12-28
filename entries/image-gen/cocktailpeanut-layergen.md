---
name: "LayerGen"
genre: "image-gen"
url: "https://github.com/cocktailpeanut/layergen"
repo: "cocktailpeanut/layergen"
license: "MIT"
stars: 92
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-09"
forks: 13
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 2677
archived: false
flags: ["unverified"]
risk_notes: "READMEでは最低限必要なディスクリートGPUメモリ量は未計測とされている。処理時間やメモリ使用量の数値はREADME記載の作者による特定環境での報告で、独立実測ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2130458474643694059"]
fetched_at: "2026-12-28T23:13:37.686420+00:00"
---

# LayerGen

## 出来ること

- 画像を、Ming-Image-0.2-Design-Layerを使って透過PNGのレイヤーに分割する。自動分割またはプロンプト指定に対応し、分割後のレイヤーを選択、移動、変形、PNGやZIPで書き出せる。レイヤー数は1〜32。

## 目的・背景

- 画像の要素を個別レイヤーとして扱い、キャンバス上で配置や編集を行えるスタンドアロンのPinokioアプリ。

## 依存関係

- 手動導入ではgit、uv、Hugging Face CLI、Python 3が必要。インストーラーがComfyUI v0.47.0、Python 3.12環境、PyTorchとモデルを導入する。Apple SiliconかつmacOS 14以降ではMLXエンジンと対応モデルを使う。モデル容量は通常19.24 GB、該当するApple Silicon環境では37.63 GBとREADMEに記載。

## 実行条件

- Pinokioから導入・起動する方法と手動導入が案内されている。Windows、Linux、macOSに対応し、Apple SiliconかつmacOS 14以降ではMLX、それ以外ではComfyUIを使用する。ComfyUIではCPUオフロードの低VRAMモードも案内されている。最低限必要なディスクリートGPUメモリ量は未計測。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PinokioのLayerGenページから1クリックで導入・起動する。手動の場合はリポジトリをcloneし、`app`で`python setup_studio.py`を実行してから、OSに応じたコマンドで`serve.py --port 8188`を起動する。画像をキャンバスに追加し、分割したい内容を入力してEnterを押す。プロンプトを空にすると自動分割する。

## 変更履歴

- 2026-12-28: 初回登録
