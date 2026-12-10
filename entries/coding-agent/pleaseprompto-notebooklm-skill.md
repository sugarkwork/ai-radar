---
name: "NotebookLM Claude Code Skill"
genre: "coding-agent"
url: "https://github.com/PleasePrompto/notebooklm-skill"
repo: "PleasePrompto/notebooklm-skill"
license: "MIT"
stars: 7810
language: "Python"
created: "2025-10-19"
updated: "2026-09-10"
forks: 916
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 161
archived: true
flags: ["low-quality", "unverified"]
risk_notes: "READMEに「This project is no longer maintained」とあり、2026年9月にアーカイブされたと記載されています。 READMEによると2026年9月時点でリポジトリはアーカイブ済みで、保守・不具合修正・サポートはなく、上流サービスの変更で動作しなくなる可能性があります。手順の実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/wuyi_ai/status/2130932528609722378"]
fetched_at: "2026-12-10T08:32:34.466373+00:00"
---

# NotebookLM Claude Code Skill

## 出来ること

- READMEは、このClaude Code SkillからNotebookLMのノートブックに質問し、アップロード済み資料をもとに回答を得る機能を説明しています。ノートブックのリンクをライブラリに保存し、質問に応じて選択する機能も記載されています。これらはREADMEの説明で、独立した動作確認ではありません。

## 目的・背景

- READMEは、ローカル文書を直接検索するときの繰り返し読み込みや手動コピーを減らし、NotebookLM経由で資料について質問できるようにする目的を説明しています。回答の正確性や幻覚の低減に関する記述は作者の説明です。

## 依存関係

- READMEには、Python 3.8以上、ローカル版Claude Code、ブラウザー自動化に使うGoogle Chromeが記載されています。初回利用時にskill内の仮想環境と依存関係を自動作成・導入すると説明されています。

## 実行条件

- READMEによるとローカルのClaude Code専用で、ネットワークアクセスのないWeb UI環境では動作しません。Googleアカウントで一度認証し、NotebookLMのノートブックを作成して資料を追加する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) `~/.claude/skills`を作成、2) `https://github.com/PleasePrompto/notebooklm-skill`を`~/.claude/skills/notebooklm`へclone、3) Claude Codeで認証設定を依頼し、開いたChromeでGoogleにログイン、4) NotebookLMでノートブックを作成して資料を追加、5) ノートブックの共有リンクをライブラリに登録し、Claude Codeから質問します。手順の再現性は未確認です。

## 変更履歴

- 2026-12-10: 初回登録
