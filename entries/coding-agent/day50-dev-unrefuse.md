---
name: "unrefuse"
genre: "coding-agent"
url: "https://github.com/day50-dev/unrefuse"
repo: "day50-dev/unrefuse"
license: "unknown"
stars: 62
language: "TypeScript"
created: "2026-12-22"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 28
commit_cadence: "daily"
commits_90d: 28
size_kb: 1075
archived: false
flags: ["unverified"]
risk_notes: "READMEにはライセンスとしてMITNC-1.0と記載されていますが、取得済みのリポジトリメタデータではライセンス不明です。適用条件は一次資料だけでは確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135406729613763012"]
fetched_at: "2026-12-23T01:27:40.503171+00:00"
---

# unrefuse

## 出来ること

- pi、opencode、Claude Codeでモデルの拒否応答を検出し、拒否文をコンテキストから外して別モデルで同じターンを再実行する。プロバイダーの拒否停止シグナル（Anthropicの`refusal`、OpenAIの`content_filter`、Geminiの`SAFETY`）は直ちに対象とし、それ以外は正規表現で候補を検出して軽量モデルに応答本文だけを確認させる。Claude Codeでは切替先モデルはツールを使わずに回答する。

## 目的・背景

- 作者は、通常の技術調査などで過剰な拒否が起きたときに別モデルへ切り替えて再試行する用途を説明しています。READMEは、各プロバイダーが禁止する内容への利用を避けるよう注意しています。

## 依存関係

- READMEの記載では、テストはNode 24以上で実行でき、追加依存関係はありません。

## 実行条件

- piとopencodeは既存の利用可能モデルを選択でき、追加設定不要とREADMEにあります。opencodeは2.6以上が対象です。Claude CodeではOpenRouter、DeepSeek、OpenAI、またはOpenAI互換URLを利用でき、該当するAPIキー、または`UNREFUSE_BASE_URL`と`UNREFUSE_MODEL`を設定します。切替時には未キャッシュのコンテキストを再送する費用見積もりが表示されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは、piが`pi install git:github.com/day50-dev/unrefuse`、opencodeが`opencode plugin add github:day50-dev/unrefuse`、Claude Codeが`claude plugin install unrefuse --marketplace day50-dev/unrefuse`です。Claude Codeでは拒否後に`/elsewhere`を呼び出して切替先を選びます。`UNREFUSE_AUTO=1`を設定すると自動切替を有効にできます。

## 変更履歴

- 2026-12-23: 初回登録
