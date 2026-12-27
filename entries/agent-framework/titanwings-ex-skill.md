---
name: "ex.skill"
genre: "agent-framework"
url: "https://github.com/titanwings/ex-skill"
repo: "titanwings/ex-skill"
license: "MIT"
stars: 1130
language: "Python"
created: "2026-03-31"
updated: "2026-08-13"
forks: 101
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 642
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明・会話例は作者による記述で、独立した実動作や再現性は未確認。Telegram連携は投稿文にあるが、提示されたREADME本文では具体的な設定手順や対応条件を確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2124476829910392851"]
fetched_at: "2026-12-27T01:03:19.046110+00:00"
---

# ex.skill

## 出来ること

- READMEによると、WeChat・iMessageのチャット履歴、スクリーンショット、または貼り付けたテキストと、任意の人物情報から会話用のペルソナSkillを生成する。作成後はスラッグで会話し、メッセージ追加による更新、会話中の修正、版履歴の表示やロールバックを行う機能が説明されている。これらはREADME上の機能説明で、動作は独立検証されていない。

## 目的・背景

- 作者は、別れた相手とのチャット履歴や記述をもとに、口調・表現・感情パターン・関係の記憶を含む会話用Skillを作るプロジェクトとして説明している。READMEの会話例は作者が示した例であり、生成品質の実証ではない。

## 依存関係

- READMEは任意の依存関係導入方法として `pip3 install -r requirements.txt` を案内している。個別の依存パッケージや版は、提示されたREADME本文から確認できない。

## 実行条件

- READMEではPython 3.9以降と表示されている。WeChatの自動抽出はWindowsまたはmacOSで、デスクトップ版WeChatへのログインが必要と記載。iMessageの自動読み取りはmacOS向け。OpenClaw、Claude Code、DeepSeek Harnessでの導入先とコマンド例もREADMEに記載されている。

対応言語: README自体には英語・中国語・スペイン語・ドイツ語・日本語・ロシア語・ポルトガル語の版へのリンクがある。これは文書の言語であり、ペルソナ生成・会話機能が対応する自然言語の一覧は確認できない。（出典: https://github.com/titanwings/ex-skill）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、対応するエージェントのSkillディレクトリへGitHubリポジトリをcloneし、`/create-ex` を実行して質問に答え、チャット履歴などを入力する。生成後は `/{slug}` で会話する。依存関係が必要な場合は `pip3 install -r requirements.txt` を実行する。詳細な環境別条件はREADMEが案内するINSTALL.mdを参照。

## 変更履歴

- 2026-12-27: 初回登録
