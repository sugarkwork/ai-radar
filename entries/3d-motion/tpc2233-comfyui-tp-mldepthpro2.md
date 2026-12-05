---
name: "ComfyUI-TP-Mldepthpro2"
genre: "3d-motion"
url: "https://github.com/tpc2233/ComfyUI-TP-Mldepthpro2"
repo: "tpc2233/ComfyUI-TP-Mldepthpro2"
license: "unknown"
stars: 12
language: "Python"
created: "2026-11-20"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 2597
archived: false
flags: ["unverified"]
risk_notes: "READMEはRTX 6000 ProとB200での実行・テストを述べているが、独立した動作確認ではない。GPU別のピークメモリ値もB200での記載であり、他環境での要件や再現性は未確認。ライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/SlipperyGem/status/2124449655899754923"]
fetched_at: "2026-11-24T04:31:11.312769+00:00"
---

# ComfyUI-TP-Mldepthpro2

> 出典の確認日時: 2026-11-24 04:30 UTC ～ 2026-11-24 04:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Depth Pro 2を使うComfyUIノードを提供する。READMEはDepth Pro 2を、シャープで時間方向に一貫したメートル単位の単眼深度推定として説明している。モデルサイズH+は872M、Lは334Mパラメータと記載。

## 目的・背景

- Depth Pro 2をComfyUIのワークフローで利用するためのカスタムノード。

## 依存関係

- READMEはrequirements.txtのインストールを案内しているが、具体的な依存パッケージは提示資料から確認できない。

## 実行条件

- READMEの作者はRTX 6000 ProおよびB200で実行・テストしたと記載。B200でのピークメモリは、H+が720p 16.3 GiB、1080p 29.5 GiB、4K 114.6 GiB、Lが720p 10.6 GiB、1080p 21.7 GiB、4K 82.6 GiB。別環境での要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerではワークフローを読み込み、不足ノードをManagerからインストールする。手動の場合はcustom_nodesで `git clone https://github.com/tpc2233/ComfyUI-TP-Mldepthpro2.git` を実行し、続けて `pip install -r ComfyUI-TP-Mldepthpro2/requirements.txt` を実行する。モデルはワークフローの初回実行時にダウンロードされるとREADMEに記載。例はリポジトリのexamplesディレクトリにある。

## 変更履歴

- 2026-12-05: 初回登録
