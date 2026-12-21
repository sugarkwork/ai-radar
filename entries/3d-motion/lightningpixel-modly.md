---
name: "Modly"
genre: "3d-motion"
url: "https://github.com/lightningpixel/modly"
repo: "lightningpixel/modly"
stars: 9104
forks: 875
open_issues: 124
size_kb: 26509
language: "TypeScript"
created: "2026-03-17"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 20
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134622845435088966"]
fetched_at: "2026-12-21T00:01:35.474618+00:00"
---

# Modly

## 出来ること

- 写真からGPU上で3Dメッシュを生成する。外部モデル・処理拡張を追加でき、インポートしたメッシュの平滑化とポリゴン削減にも対応するとREADMEは説明している。

## 目的・背景

- 画像から3Dモデルを生成し、ワークフローをデスクトップ上で管理するためのオープンソースアプリ。

## 依存関係

- ソースからの起動にはnpmの依存関係とPython仮想環境が必要。Python依存関係はapi/requirements.txtからインストールする。モデルの利用条件は各拡張に依存する。

## 実行条件

- README記載の対応OSはWindows、Linux、Apple Silicon macOS。AMD GPUはLinuxとWindowsでROCm経由の対応を説明している。GPUメモリの必要量はモデルや重みの種類によって異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式Releasesから対応OS用インストーラーを取得する。
2. Models画面でInstall from GitHubを選び、公式拡張のHTTPS URLを入力する。
3. モデル拡張の場合はモデルまたは対応する重みの種類をダウンロードする。

ソース起動の場合はリポジトリ直下でlaunch.bat（Windows）または./launch.sh（Linux/macOS）を実行する。開発起動ではnpm install、apiディレクトリでPython仮想環境作成・有効化とpip install -r requirements.txtを行い、リポジトリ直下に戻ってnpm run devを実行する。

## 変更履歴

- 2026-12-21: 初回登録
