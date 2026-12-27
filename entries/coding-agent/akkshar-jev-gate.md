---
name: "jev-gate"
genre: "coding-agent"
url: "https://github.com/Akkshar/jev-gate"
repo: "Akkshar/jev-gate"
license: "MIT"
stars: 0
language: "Python"
created: "2026-11-18"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 52
archived: false
flags: ["unverified"]
risk_notes: "記載された性能・挙動はREADMEにある作者の説明で、独立した実機検証はしていません。提供されたREADMEは末尾が途中で切れているため、セットアップ手順や全依存条件は確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124495691871379821"]
fetched_at: "2026-12-27T03:33:29.108068+00:00"
---

# jev-gate

## 出来ること

- Claude CodeのPreToolUseフックとしてBashとPowerShellのコマンドをリスク判定し、条件に応じてaskまたはdenyに振り分ける。READMEでは、正規表現による安全コマンド判定・危険コマンド拒否、モデルによる判定、unrunを使ったスナップショット、承認履歴の学習、ローカル分類器の学習と推論を説明している。バックエンドとしてlocal、Groq、Jev、noneを挙げている。

## 目的・背景

- コマンド実行前に危険度を判定し、危険な操作の承認を求めたり拒否したりすること、および承認済み操作をunrunで元に戻せるようにすることを目的としてREADMEで説明している。

## 依存関係

- READMEはClaude CodeのPreToolUseおよびPostToolUse系フックとの連携を説明している。任意機能としてunrun、Groq API、TypeSafe AIのJevを挙げている。具体的なPythonバージョンやインストール手順は提供されたREADME抜粋から確認できない。

## 実行条件

- README記載ではPython製で、localバックエンドはネットワーク不要、GroqとJevバックエンドはそれぞれAPIキーが必要。Claude Codeのフックとして動作させる構成を説明している。OSや対応バージョンの詳細は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME抜粋には導入・フック登録の手順が含まれていない。設定方法として、config.json、JEV_GATE_BACKEND環境変数、またはCLIの--backendでバックエンドを指定すると説明している。ローカル分類器を使う場合はbackendをlocalに設定する。

## 変更履歴

- 2026-12-27: 初回登録
