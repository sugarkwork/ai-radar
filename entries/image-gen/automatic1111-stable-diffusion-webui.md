---
name: "AUTOMATIC1111/stable-diffusion-webui"
genre: "image-gen"
url: "https://github.com/AUTOMATIC1111/stable-diffusion-webui"
repo: "AUTOMATIC1111/stable-diffusion-webui"
license: "AGPL-3.0"
stars: 165427
language: "Python"
created: "2022-08-22"
updated: "2026-03-02"
forks: 30758
open_issues: 2512
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 36552
archived: false
flags: ["unverified"]
risk_notes: "手順は公式READMEの記載に基づく。実機での動作、現在の環境での再現性、投稿者が述べる速度・安定性の評価は未確認。READMEはPython 3.10.6を案内し、新しいPythonはtorchをサポートしないと記載しているため、実行条件は対象環境と依存関係の案内を確認すること。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:02:10.055131+00:00"
---

# AUTOMATIC1111/stable-diffusion-webui

## 出来ること

- 公式READMEは、Stable Diffusionのtxt2img・img2img、outpainting・inpainting、アップスケール、Control用の各種設定、プロンプト編集、バッチ処理、学習機能、APIなどを備えたWeb UIとして説明している。これらはREADMEに記載された機能であり、個々の環境での品質や効果を実測したものではない。

## 目的・背景

- Stable Diffusionをブラウザー上のインターフェースから利用し、画像生成や編集、設定、学習などを行うためのソフトウェア。READMEではGradioライブラリーを使用すると説明している。

## 依存関係

- READMEのWindows自動導入手順はPython 3.10.6とGitを要求し、Linux手順はディストリビューション別のパッケージを案内している。追加の依存関係はREADMEからDependenciesの案内を参照する。

## 実行条件

- READMEにはWindows 10/11とNVIDIA GPU向けの手順、Windows自動導入手順、Linuxの導入手順がある。Windows自動導入ではPython 3.10.6を指定し、より新しいPythonはtorchをサポートしないと記載。GPUや追加依存関係などの詳細条件はREADME内の環境別案内を参照。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows自動導入の場合、公式READMEの手順は、1) Python 3.10.6をインストールして「Add Python to PATH」を有効にする、2) Gitをインストールする、3) 公式リポジトリを取得する（例: `git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git`）、4) 通常ユーザーとして `webui-user.bat` を実行する、という順序。これはREADMEに記載された手順で、実機での再現確認はしていない。

## 変更履歴

- 2026-12-16: 初回登録
