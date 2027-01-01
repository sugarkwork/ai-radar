---
name: "Bungee"
genre: "agent-framework"
url: "https://github.com/sherwinvishesh/bungee"
repo: "sherwinvishesh/bungee"
flags: ["unverified"]
risk_notes: "READMEにある性能・テスト結果は作者による報告で、独立した実測ではない。Windows版は実機で未実行とREADMEに記載されている。"
stars: 856
forks: 113
open_issues: 0
size_kb: 5914
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/TheArthiAI/status/2137771772711989759"]
fetched_at: "2027-01-01T04:40:19.417980+00:00"
---

# Bungee

## 出来ること

- 画面を読み取り、アプリ内でクリックや入力を行うデスクトップエージェント。各操作の前に内容と取り消し方を記録し、直前の操作やタスク全体、指定した手順まで戻す機能をREADMEで説明している。

## 目的・背景

- ユーザーがタスク全体を指示し、実行中の画面を見ながら操作を任せられるツールとして紹介されている。ローカルモデルまたはユーザー自身のキーを使うクラウドモデルで実行できるとREADMEに記載。

## 依存関係

- Node.js 22以降が必要。READMEは、インストール後にElectronとsherpa-onnx音声ライブラリを配布元から取得すると説明している。

## 実行条件

- README記載の条件は、macOS 14以降のApple silicon、またはX11デスクトップのLinux。Windows版はパッケージに含まれるが、実機では未実行と記載されている。macOSではAccessibilityとScreen Recordingの許可が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以降の環境で `npx bungee-irci` を実行して起動またはインストールする。モデルを選択し、キーを押しながら音声で指示するか、ショートカットからテキストで指示する。

## 変更履歴

- 2027-01-01: 初回登録
