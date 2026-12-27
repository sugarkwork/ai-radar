---
name: "old-coder"
genre: "coding-agent"
url: "https://github.com/AmazingAng/old-coder"
repo: "AmazingAng/old-coder"
license: "MIT"
stars: 779
language: "Python"
created: "2026-07-27"
updated: "2026-11-23"
forks: 63
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 8723
archived: false
flags: ["unverified"]
risk_notes: "READMEは、この仕組みが仕様に書かれた制約を実行可能な証拠にする一方、仕様の完全性や検査器・対応付けの真正性は証明しないと説明している。リポジトリのデモ報告では、過去の成功状態の再検証で欠陥と不健全なミューテーション実行器が見つかったと記載されている。README記載の機能・報告内容は独立に実機検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124655165999391180"]
fetched_at: "2026-12-27T06:18:37.992377+00:00"
---

# old-coder

## 出来ること

- コーディングエージェントに、実装前のテスト計画（SPEC）と実装後の検査結果レポート（EVIDENCE）を作成させるワークフローを提供する。READMEは、テスト一式、型・lint・複雑度、変更行カバレッジ、ミューテーションテスト、プロパティベーステスト、実行確認、依存関係・秘密情報の検査などをチェック項目として挙げ、タスクのリスクに応じて検査を選ぶと説明している。仕様が完全か、検査器が正しいかを自動で証明するものではない。

## 目的・背景

- READMEでは、コードを逐行レビューする代わりに、エージェントへ制約と検査を課し、利用者は実装前の仕様案と実装後の証拠レポートを確認する考え方として紹介している。未実施・未確認の検査は`unverified`と表示し、仕様承認がなければその旨をレポートに記載して確信度を限定するよう定めている。

## 依存関係

- スキル本体はMarkdownとして配布される。READMEは、他のエージェントでは`skills/old-coder/SKILL.md`をAGENTS.md、ルールファイルまたはシステムプロンプトに加え、`references/`ディレクトリも一緒に置く方法を案内している。デモの実行にはPython 3、仮想環境、`requirements-dev.txt`記載の開発依存関係が必要とREADMEに記載されている。

## 実行条件

- READMEはClaude Code、Codex CLI、Cursor、Aider、および指示に従う独自エージェントループでの利用を案内している。Claude Codeではスキルフォルダに配置して`/old-coder`を呼び出すか、高い保証を求める依頼で起動する方法を記載。その他のエージェントではスキルファイルと参照ディレクトリをエージェントの指示設定に追加する。README記載の対応範囲であり、各環境での独立動作確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は`npx skills add https://github.com/amazingang/old-coder --skill old-coder`。手動導入ではClaude Codeのスキルフォルダへコピーするか、他のエージェントのAGENTS.md、ルールファイルまたはシステムプロンプトに`skills/old-coder/SKILL.md`を追加し、`references/`も併置する。導入後は、実装前にSPECをレビューして承認し、完了後にEVIDENCEを確認する。

## 変更履歴

- 2026-12-27: 初回登録
