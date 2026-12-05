---
name: "Local Code"
genre: "coding-agent"
url: "https://github.com/drawthingsai/local-code-community"
repo: "drawthingsai/local-code-community"
license: "GPL-3.0"
stars: 177
language: "C"
created: "2026-10-21"
updated: "2026-11-25"
forks: 13
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 214426
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたモデル性能や機能は独立検証していない。対応する自然言語の範囲はREADMEで確認できず不明。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/BaiZhongzh20198/status/2125498120280924646"]
fetched_at: "2026-11-25T09:13:30.126436+00:00"
---

# Local Code

> 出典の確認日時: 2026-11-25 09:12 UTC ～ 2026-11-25 09:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、Apple Silicon向けのLLM推論、モデルごとに調整したコーディング用ハーネス、Python・Node.js・シェル等を含むエージェント実行環境をひとつのアプリにまとめていると説明されています。選んだファイルを対象に、データ分析、グラフ作成、文書やスライドの作成、ソフトウェア開発などのタスクを進められるとのことです。タスクや会話の保存、中断した生成の再開、作業中の指示変更、コンテキストのディスク保存も挙げられています。

## 目的・背景

- READMEは、推論エンジンやモデルに加え、タスクの継続性や作業への介入、長い会話のコンテキスト保持などを備えた、実作業向けのエージェントを説明しています。このリポジトリにはアプリとCLIのソースコード、および利用ライブラリやベンダー依存物が含まれると記載されています。

## 依存関係

- README記載のアプリ内環境には、OSHと一般的なUnixコマンド、Python 3.14とNumPy・pandas等、Node.js 24とnpm/npx、Lean 4、Z3、LibreOffice、FFmpeg、WebKitブラウザーなどが含まれます。利用可能な機能には、アプリやOSの権限付与が必要なものがあります。

## 実行条件

- READMEでは、対象をMac・iPad・iPhoneとして説明しています。端末内推論はApple Silicon上で動作し、オフライン利用も可能との記載があります。モデルの推奨は端末メモリー量によって異なり、例えば32 GB未満ではInkling 2 Mini（3-bit S）、96 GB以上ではDeepSeek 4.1 Flash 1017が推奨されています。モデルは数GBから数百GBのダウンロードサイズとされます。クラウドモデルを選ぶ場合、プロンプト、ファイル内容、ツール出力が選択先のプロバイダーに送られるとREADMEに記載されています。エージェントのツールはアプリのサンドボックス内で動き、許可したフォルダーにアクセスします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、アプリは https://getlocalcode.app から入手します。初回設定で端末メモリーに応じたモデルが提案され、後から別のモデルに切り替えられます。プロジェクト用のワークスペースを選び、必要なフォルダーや機能へのアクセスを許可して利用します。

## 変更履歴

- 2026-12-05: 初回登録
