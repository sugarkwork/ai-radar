---
name: "computer-use-mcp"
genre: "mcp-server"
url: "https://github.com/Froredion/computer-use-mcp"
flags: ["unverified"]
risk_notes: "READMEには必要なNode.js・npmのバージョンとMCPクライアントへの接続設定が記載されていない。著者のベンチマークは少数の自作タスクによるもので、一般的な性能や長期安定性は確認されていない。"
repo: "Froredion/computer-use-mcp"
stars: 0
forks: 0
open_issues: 0
size_kb: 4923
language: "TypeScript"
created: "2026-10-07"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/KOF97AI/status/2137871270448423025"]
fetched_at: "2026-12-29T12:51:37.745224+00:00"
---

# computer-use-mcp

## 出来ること

- 画面のアクセシビリティ情報やローカルOCRを使って要素を探し、JavaScriptまたはステップのリストで操作・分岐・再試行・結果確認をまとめて実行できる。成功した操作の保存と再実行、3D環境での対象検出や移動にも対応するとREADMEは説明している。

## 目的・背景

- スクリーンショットを繰り返し扱う代わりに画面構造のテキスト化と操作の一括実行を使う設計。著者はmacOS上の自作デスクトップ課題でClaudeと本サーバーを組み合わせた場合の平均7.4秒を報告しているが、比較対象とはモデルが異なり、課題数も少ない。

## 依存関係

- READMEのビルド手順ではnpmを使用する。操作にはClaudeなどのMCPクライアントを利用できる。

## 実行条件

- 主な対象はmacOSとWindows。READMEによるとLinuxでは主に基本操作に限られ、画面構造取得、検索、OCR、ネイティブ入力はmacOSとWindowsのみ。モデルにコンピューターの全面的な操作権限を与えるため、READMEは監督と別ユーザーアカウントまたは仮想マシンの利用を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをcloneし、ディレクトリ内で `npm install`、続けて `npm run build` を実行する。READMEによると本リポジトリのサーバーはnpmで配布されておらず、`npx computer-use-mcp` は上流の別パッケージをインストールする。

## 変更履歴

- 2026-12-29: 初回登録
