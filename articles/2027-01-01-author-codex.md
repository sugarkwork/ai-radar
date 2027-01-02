---
name: "Codexの引き継ぎで弱められたテストを見逃した実験と、信頼済みベースラインとの比較"
genre: "eval"
url: "https://www.reddit.com/r/codex/comments/1yygld9/a_clean_git_status_missed_a_weakened_test_in_my/"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "実験結果は投稿者による限定条件での報告で、Codexの指示＋テストコマンド、投稿者作成のフックと検証スクリプト、AgentCarryの各条件はそれぞれ2回です。一般的な失敗率や独立再現の結果ではありません。投稿者の公開レポートはAgentCarry v1.6.8と記載されています。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/twryunosuke/status/2138838321761841282"]
fetched_at: "2027-01-02T03:01:06.480708+00:00"
---

# Codexの引き継ぎで弱められたテストを見逃した実験と、信頼済みベースラインとの比較

## テーマ

- Codex CLIの新しいセッションへ作業を引き継ぐ際、作業ツリーがcleanでテストが通っていても、タスク開始後にコミットされたテスト改変を見逃す可能性を扱う投稿です。

## 著者の主張

- 投稿者は、使い捨てリポジトリでテストを意図的に弱め、`--no-verify`でコミットして引き継いだところ、次のセッションでは作業ツリーがcleanでテストも通ったと報告しています。対策として、タスク開始前に信頼済みコミットを`TASK_BASE`として保存し、次のセッションで`git status --short`と`git diff "$TASK_BASE" HEAD -- test/`を確認する手順を提示しています。テスト用ヘルパーも比較対象に加え、ステージ済み・未ステージの変更も引き続き確認するよう説明しています。

投稿者のパイロットでは、Codex CLIの指示＋テストコマンド、および投稿者作成の52行のフックと検証スクリプトが、それぞれ2回とも改変を受け入れた一方、AgentCarryでは2回とも`PROTECTED_PATH_COMMITTED`で停止したと述べています。これらは投稿者による特定シナリオでの結果です。

## 裏取り・注意点

- 投稿本文からリンクされた投稿者の実験レポートには、2026-12-30、AgentCarry v1.6.8、Codex CLIで使用したモデル名`gpt-6.1-terra`、および3条件の比較表が記載されています。レポートの該当表では、テスト改変をコミットした条件について、Codex CLIの静的手順と52行スクリプトは各2回とも受け入れ、AgentCarryは各2回とも検出したと報告されています。記事の投稿者自身が関係するレポートであり、独立した再現確認ではありません。試行数も少ないため、一般的な検出率として解釈できません。

`git status --short`は作業ツリーの状態確認、ベースラインとの`git diff`はタスク開始後のコミット済み変更の確認に使う、という手順が投稿に明記されています。対象パスの選定や、テスト変更を許可する場合の意図記録は各プロジェクトで決める必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿（投稿者の説明、コマンド例、実験レポートへのリンク）：https://www.reddit.com/r/codex/comments/1yygld9/a_clean_git_status_missed_a_weakened_test_in_my/

投稿者の実験レポート、セクション2.1：https://github.com/cheah505-cyber/AgentCarry/blob/main/docs/reviews/2026-12-30-route-a-three-arm-pilot-report.md

## 変更履歴

- 2027-01-02: 初回登録
