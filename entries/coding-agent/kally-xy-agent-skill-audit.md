---
name: "agent-skill-audit"
genre: "coding-agent"
url: "https://github.com/kally-xy/agent-skill-audit"
repo: "kally-xy/agent-skill-audit"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-26"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 19
archived: false
flags: ["unverified"]
risk_notes: "READMEにある400件のスキルを使った報告は作者による記述で、独立検証ではありません。危険な内容やプロンプトインジェクションの検出はヒューリスティックであり、悪意の証明ではないとREADMEに記載されています。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/tnprmdym24/status/2138273728987631635"]
fetched_at: "2026-12-30T14:28:53.149763+00:00"
---

# agent-skill-audit

## 出来ること

- スキルディレクトリを読み取り専用で走査し、SKILL.mdのYAML frontmatterや必須項目の欠落、スキル名の重複、危険な内容のパターン、秘密情報らしき値、プロンプトインジェクション表現、SKILL.md内の存在しない相対リンクを報告する。スクリプトの同梱状況やワークスペース文脈ファイルの状態も確認できる。JSON出力と終了コードのしきい値設定に対応する。検出結果のうち危険な内容・プロンプトインジェクションは人間の確認を促すヒューリスティックで、悪意の証明ではない。

## 目的・背景

- エージェントに読み込ませる前に、スキル集の構造上の問題や注意すべき記述、秘密情報らしき値を確認するためのツール。READMEはスキル内のスクリプトを実行しない読み取り専用ツールと説明している。

## 依存関係

- READMEによると外部依存なし。Python標準ライブラリのみ。

## 実行条件

- Python 3.10以降。pipでインストールするか、チェックアウトから `PYTHONPATH=src python3 -m agent_skill_audit path/to/skills` で実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install agent-skill-audit` の後、`agent-skill-audit ~/.config/agent/skills` のように対象ディレクトリを指定する。警告以上で終了コード1にする例は `agent-skill-audit skills/ --fail-on warning`。

## 変更履歴

- 2026-12-30: 初回登録
