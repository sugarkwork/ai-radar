---
name: "Agent Skills"
genre: "link-inspiration"
url: "https://agentskills.io/"
pricing: "unknown"
pricing_detail: "Agent Skills形式自体の料金は公式ページに記載なし。"
signup_required: false
flags: []
type: "link"
added: "2026-12-06"
first_seen: "2026-12-06"
risk_notes: ""
sources: ["https://x.com/stretchcloud/status/2129362181443801503"]
fetched_at: "2026-12-06T01:40:30Z"
---

# Agent Skills

## 目的

- AIエージェントに専門知識や作業手順を追加するための、軽量なオープン形式。公式仕様では、スキルは最低限SKILL.mdを含むディレクトリとして定義されている。

## 何ができるか

- 公式仕様に沿って、スキル用フォルダにSKILL.mdを作成する。YAMLフロントマターには必須のnameとdescriptionを記載し、本文に指示を書く。scripts、references、assetsなどは必要に応じて追加できる。エージェントはまずnameとdescriptionを読み、タスクに合えばSKILL.md全体を読み込み、必要に応じて同梱コードや参照ファイルを使う。クライアントごとの対応状況や実用・再現性は個別に確認が必要。

対応言語: 利用者向け自然言語の対応範囲は公式仕様で特定されていない。スクリプトの言語はエージェント実装に依存し、Python、Bash、JavaScriptが一般的な例として挙げられている。（出典: https://agentskills.io/specification）
日本語対応: Agent Skills形式または各エージェントの日本語対応について、確認した公式ページに明示なし。不明。（出典: https://agentskills.io/specification）

## 料金

- 公式サイトに形式自体の料金情報は見当たらず、不明。

## 登録の要否

- 公式サイトの仕様閲覧と形式の利用手順に、サイトへの登録要件は記載されていない。各対応クライアントのアカウント要件は別途確認が必要。

## 変更履歴

- 2026-12-06: 初回登録
