---
name: "ComfyUI-Cupid3D"
genre: "3d-motion"
url: "https://github.com/Nekodificador/ComfyUI-Cupid3D"
repo: "Nekodificador/ComfyUI-Cupid3D"
license: "GPL-3.0"
stars: 73
language: "Python"
created: "2026-11-22"
updated: "2026-11-27"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 1371
archived: false
flags: ["unverified"]
risk_notes: "実験中で開発途上とREADMEに記載。作者による動作確認はWindows 11、torch 2.10+cu130、RTX 5090の環境。入力画像719×719でピーク約11.5 GB VRAMという値も作者の測定で、他環境での再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2124912611653198129"]
fetched_at: "2026-12-27T15:51:47.458072+00:00"
---

# ComfyUI-Cupid3D

## 出来ること

- ComfyUIの「Cupid3D Reconstruct」ノードは画像と任意のマスクを受け取り、メッシュとカメラ情報を返す。READMEはカメラが入力画像のフレームに対応し、同じ画像を背景にしたPreview3D、Load3DまたはNKD Preview 3Dでレンダリングを重ねられると説明している。メッシュには頂点カラーと法線があり、焼き込みテクスチャは出力しない。

## 目的・背景

- CUPIDをComfyUIから利用し、写真1枚から対象の3D再構成と撮影カメラの推定を行うためのラッパー。READMEでは実験中・開発途上とされている。

## 依存関係

- README記載の追加パッケージはspconv-cu126、easydict、指定コミットのutils3d。NVIDIA GPUとCUDA 12.x toolkitが必要。初回実行時にhbb1/Cupidから約7 GBの重みを取得し、DINOv2もtorch.hub経由で必要。

## 実行条件

- 作者の確認環境はWindows 11、torch 2.10+cu130、RTX 5090。READMEのVRAM値は719×719入力でピーク約11.5 GBという作者測定。Linuxについては上流がLinuxのみでテスト済みと記載。ホットリローダー使用時は本パックを除外するようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUIのcustom_nodes/へcloneし、ComfyUIが使うPython環境でREADME記載のpip installコマンドを実行する。ComfyUIを起動し、サイドバーのTemplatesで「Cupid」を検索してワークフローを開く。最初の例を同梱状態で動かすにはassets/cupid_test_dragon.pngをComfyUIのinput/へコピーする。

## 変更履歴

- 2026-12-27: 初回登録
