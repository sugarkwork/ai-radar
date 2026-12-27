---
name: "winnow"
genre: "coding-agent"
url: "https://github.com/GhalebDweikat/winnow"
repo: "GhalebDweikat/winnow"
license: "MIT"
stars: 117
language: "Python"
created: "2026-09-16"
updated: "2026-10-06"
forks: 13
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1225
archived: false
flags: ["unverified"]
risk_notes: "READMEではJevはearly accessで、利用にはTypeSafeのAPIキーとwaitlist参加が必要と説明されています。adapter利用時はAnthropicの認証情報が必要で、判定対象のツール出力などがTypeSafeまたはAnthropicへ送信されます。判定精度や実用性は独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137179295038513288"]
fetched_at: "2026-12-27T17:01:34.570388+00:00"
---

# winnow

## 出来ること

- Claude CodeのRead、Bash、Grepなどの大きな出力をブロックに分け、各ブロックが現在のタスクに必要かを判定します。必要または判定が不確かなブロックはそのまま残し、不要と判定したブロックは全文をキャッシュしたうえで、要約と復元用キーを含む短いスタブに置き換えます。READMEによると、出力にエラーがある場合は隠さず、不確かな判定も保持します。プロンプト時にはプロジェクトのmemoryファイルなどを関連度で選び、Claude Codeへ注入する機能もあります。

## 目的・背景

- 大きなツール出力がClaude Codeのコンテキストを消費することを抑えつつ、必要な内容をキーで後から復元できるようにするツールです。READMEは、winnowが変更するのはClaudeが見る内容であり、ディスク上のファイル、実行されたコマンド、Claude Codeのトランスクリプトには変更を加えないと説明しています。

## 依存関係

- README記載の判定方法は、TypeSafeのJev、またはAnthropic認証情報を使うClaude Haiku 4.5ベースのadapterです。要約にはAnthropic認証情報を使います。Jev判定ではTYPESAFE_API_KEY、adapterではANTHROPIC_API_KEYまたはant CLIの認証プロフィールが案内されています。

## 実行条件

- README記載の要件はPython 3.10以上、uv、function hooksを有効にしたClaude Code 2.1.260以上です。function hooksを有効にするにはClaude Code設定のCLAUDE_CODE_ENABLE_FUNCTION_HOOKSを1にします。判定用キーが設定されていない間はhookは出力をそのまま通すとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、まずClaude Codeの設定でfunction hooksを有効にし、`git clone https://github.com/GhalebDweikat/winnow.git`、`claude plugin marketplace add ./winnow`、`claude plugin install winnow@winnow`の順に実行します。その後、判定用キーを設定して新しいClaude Codeセッションを開き、長いファイルを読むと動作確認できます。キーなしで合成データを試す場合は`uv run --project winnow/sidecar winnow demo --fake`を使います。

## 変更履歴

- 2026-12-27: 初回登録
