---
name: "Zero Slop"
genre: "coding-agent"
url: "https://github.com/manavmishra/ZeroSlop"
repo: "manavmishra/ZeroSlop"
license: "MIT"
language: "Python"
created: "2026-08-03"
updated: "2027-01-01"
forks: 9
open_issues: 11
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 70
size_kb: 57047
archived: false
flags: ["unverified"]
risk_notes: "README内の性能比較・評価結果は作者側の報告で、独立検証ではありません。実用上の効果や再現性は未確認です。"
stars: 216
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dopamine_crypto/status/2129938990593720397"]
fetched_at: "2027-01-02T09:54:35.623976+00:00"
---

# Zero Slop

## 出来ること

- AI文章に見られる定型表現や構成パターンを検出する0〜100のローカル文章スコア、原稿の固有情報を確認するチェック、元原稿との比較を使い、対応するAIアシスタント上で編集を案内します。READMEでは294個の重み付きパターンと96語の語彙を使うと説明しています。スコアは文章のパターンを示すもので、誰が書いたかを判定するものではありません。

## 目的・背景

- AI生成の下書きにある定型表現などを見直し、元の主張・条件・用語・文体を保つ編集を支援することを目的としています。READMEは、ローカルチェックだけでは言い換えがすべて同じ意味だと保証できず、アシスタントが主張全体を比較して内容の欠落を確認する必要があると説明しています。

## 依存関係

- スキルの編集ワークフローには、Claude Code、Codexなどスキルに対応するAIアシスタントが必要です。READMEにはAIモデルとしてClaude、GPTなどの例があります。ローカル採点はモデル呼び出しなしでも利用できます。

## 実行条件

- README記載の基本インストールは `npx skills add manavmishra/ZeroSlop --global` です。インストール後は `/zero-slop (文章)` で編集し、`/zero-slop inspect (文章)` で編集せず検出箇所を確認します。オプションのGitHubリリース確認は `ZS_NO_UPDATE_CHECK=1` で無効化できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. スキル対応アシスタントで `npx skills add manavmishra/ZeroSlop --global` を実行します。
2. `/zero-slop (文章)` を実行して編集を案内させます。
3. 検出箇所だけ見る場合は `/zero-slop inspect (文章)` を使います。
4. 元原稿との意味・条件・形式の比較を確認します。

## 変更履歴

- 2027-01-02: 初回登録
