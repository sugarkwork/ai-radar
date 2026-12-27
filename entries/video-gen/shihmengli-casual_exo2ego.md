---
name: "Casual Exo2Ego"
genre: "video-gen"
url: "https://github.com/ShihMengLi/casual_exo2ego"
repo: "ShihMengLi/casual_exo2ego"
license: "MIT"
stars: 127
language: "Python"
created: "2026-12-10"
updated: "2026-12-15"
forks: 12
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 28200
archived: false
flags: ["unverified"]
risk_notes: "READMEでは重み全体を約113 GBとし、x86_64 Linux、NVIDIA H200、CUDA 12.8でのテストを記載。民生用GPUでの必要VRAMはREADMEから確認できず、別環境での実用性は未確認。SAM 3、SAM 3D Body、SMPL-X等は個別のアクセス・ライセンス条件がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131609926334329063"]
fetched_at: "2026-12-27T13:21:59.896040+00:00"
---

# Casual Exo2Ego

## 出来ること

- 第三者視点の録画から一人称視点の動画を生成する。READMEはブラウザデモまたはCLIでの実行方法を掲載している。

## 目的・背景

- リポジトリの説明では、第三者視点の映像を一人称視点の映像へ変換する手法を提供する。

## 依存関係

- README記載のセットアップはPython 3.12、PyTorch 2.10.0、torchvision 0.25.0（CUDA 12.8向け）を導入し、`requirements.txt`をインストールする。実行にはSAM 3、MoGe-2、SAM 3D Body、SMPL-X、Pi3X、MiniMax H3関連モデルなどの重みが必要。重み全体は約113 GBと記載。

## 実行条件

- READMEはx86_64 Linuxを指定し、NVIDIA H200とCUDA 12.8でテストしたと記載。SAM 3とSAM 3D BodyはMetaへのアクセス申請が必要。SMPL-Xは公式サイトで登録・ライセンス同意が必要。民生用GPUでの必要VRAMは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリルートでREADMEの手順に従い環境を作成して依存関係と各重みを用意する。サンプル動画は `./run.sh run --video examples/videos/horsejump-high.mp4 --frames 39` で実行でき、出力先は `outputs/horsejump-high/generated.mp4`。自分の動画では、必要に応じて `./run.sh prepare --video /path/to/clip.mp4 --until body` で人物IDを確認し、`./run.sh run --video /path/to/clip.mp4 --person-id 1 --start-frame 0 --frames 56` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
