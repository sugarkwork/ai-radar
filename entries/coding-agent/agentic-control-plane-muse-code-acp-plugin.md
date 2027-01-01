---
name: "Agentic Control Plane for Meta Muse Code"
genre: "coding-agent"
url: "https://github.com/agentic-control-plane/muse-code-acp-plugin"
repo: "agentic-control-plane/muse-code-acp-plugin"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-08-18"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 54
archived: false
flags: ["unverified"]
risk_notes: "ベータ版。READMEによると、対話セッションでの ask 往復と live PreToolUse payload は実モデル実行で未検証。実用性・再現性は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:47:06.232414+00:00"
---

# Agentic Control Plane for Meta Muse Code

## 出来ること

- Muse Codeのツール呼び出し前にAgentic Control Planeへ問い合わせ、ポリシーに応じて許可・確認・拒否を返す。呼び出し後の出力スキャンと、セッションのレシート行・アクティビティログも扱う。ゲートウェイに接続できない場合、対話セッションは警告を出して fail open、無人実行ティアは fail closed とREADMEに記載されている。

## 目的・背景

- Muse Codeのフックは同ソフトのサンドボックス外で実行され、環境変数がクリアされるとREADMEは説明している。資格情報に近いサプライチェーン依存を避ける理由から、依存なし・ビルド手順なしの単一ESMファイルとしていると作者が記載。

## 依存関係

- READMEはフックを依存なしと説明している。Agentic Control Planeワークスペースへの接続が必要で、認証情報はACP installerが ~/.acp/credentials に書き込む。

## 実行条件

- Muse Codeのプラグイン管理には実験フラグ MUSE_EXPERIMENTAL_PLUGINS=1 が必要とREADMEに記載。インストールにはNode.jsのnpmとMuse CLIを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動手順: `npm install -g @agenticcontrolplane/muse-code` を実行し、`MUSE_EXPERIMENTAL_PLUGINS=1 muse plugins install "$(npm root -g)/@agenticcontrolplane/muse-code" --scope user`、続けて `MUSE_EXPERIMENTAL_PLUGINS=1 muse plugins approve acp` を実行する。別案として `curl -sf https://agenticcontrolplane.com/install.sh | bash -s -- --only=muse` が記載されている。確認は新しいセッションで非機密のプロジェクトファイルを読ませ、Activity → Calls に対応する判断が記録されるか見る。

## 変更履歴

- 2027-01-01: 初回登録
