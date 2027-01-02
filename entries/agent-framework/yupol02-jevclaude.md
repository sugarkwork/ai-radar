---
name: "JevClaude"
genre: "agent-framework"
url: "https://github.com/Yupol02/jevclaude"
repo: "Yupol02/jevclaude"
language: "TypeScript"
license: "MIT"
stars: 2
created: "2026-11-25"
updated: "2026-12-02"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 27
size_kb: 840
archived: false
flags: ["unverified"]
risk_notes: "ベンチマークは各条件3回の小規模サンプルで、READMEも数値の一般化に注意を促している。iOSはREADMEで実験段階とされる。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2126307733473206348"]
fetched_at: "2027-01-02T03:32:51.652936+00:00"
---

# JevClaude

## 出来ること

- Claude Codeが作成した短いテスト計画を、モバイル端末上でまとめて実行し、結果を返す。READMEでは、要素の選択、ステップの成否、エラー表示、危険操作の判定にTypeSafe Jevを使い、それ以外に画面状態やテキストをルールで判定し、再実行にはリプレイキャッシュを利用すると説明している。MCPツールとしてrun_plan、list_devices、snapshot、run_flow、resume_flowを提供する。README記載の比較測定は著者の報告であり、サンプル数は各条件3回。

## 目的・背景

- READMEによると、Claude Code単独で端末を操作する場合は各ステップでLLMターンが必要になる。JevClaudeは端末のアクセシビリティツリー、決定的な照合、キャッシュ、Jevによる小さな判断を組み合わせ、Claudeへの問い合わせを停止時や不確かな場合に限る設計としている。

## 依存関係

- README記載の前提はNode.js 20以降。AndroidではadbとUSBデバッグ可能な端末またはエミュレーターが必要。iOSではmacOS、Xcode、起動済みシミュレーターが必要。Jev利用にはTYPESAFE_API_KEY、またはCLOUDFLARE_ACCOUNT_IDとCLOUDFLARE_API_TOKENを設定する。Androidの任意セットアップではUiAutomator2サーバーを使用し、iOSセットアップではWebDriverAgentをインストールする。

## 実行条件

- READMEではAndroidは実機で検証済み、iOSは実装済みだが実験段階としている。計画ファイルはプレーンなトルコ語または英語で作成でき、形式は.md、.txt、またはNode.js 22以降で.pdf。Androidはadbと接続端末またはエミュレーターを使用する。

対応言語: テスト計画の自然言語入力はトルコ語・英語。READMEはplan parserの例としてトルコ語・英語の双方を記載。（出典: https://github.com/Yupol02/jevclaude）
日本語対応: テスト計画の自然言語入力についてREADMEが明記する対応言語はトルコ語と英語。日本語の対応はREADME上で確認できない。（出典: https://github.com/Yupol02/jevclaude）

## 最短手順

- Node.js 20以降を用意し、プロジェクトで `npx jevclaude init` を実行してClaude Code skill、MCP設定、設定ファイルを作成する。`.env` にJevのAPI認証情報を設定し、Android端末を接続して `npx jevclaude setup android` と `npx jevclaude doctor` を実行する。Claude Codeに端末テストを依頼し、作成された計画を `run_plan` で実行する。READMEにはYAMLフローを `node dist/cli.js run examples/flows/settings-smoke.yaml --html report.html` で実行する例もある。

## 変更履歴

- 2027-01-02: 初回登録
