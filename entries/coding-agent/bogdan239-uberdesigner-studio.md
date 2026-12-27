---
name: "uberdesigner studio"
genre: "coding-agent"
url: "https://github.com/bogdan239/uberdesigner-studio"
repo: "bogdan239/uberdesigner-studio"
license: "AGPL-3.0"
stars: 184
language: "JavaScript"
created: "2026-11-18"
updated: "2026-11-19"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 980
archived: false
flags: ["unverified"]
risk_notes: "トークン数・所要時間は作者による2026-11-18のOpus 5.5での小規模計測（3サイト、変更15件）で、結果はプロジェクトにより異なる。README記載の数値や手順の独立再現は未確認。READMEにはNode.jsの最低バージョンが記載されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sumika45379/status/2124652901574557800"]
fetched_at: "2026-12-27T07:09:01.077955+00:00"
---

# uberdesigner studio

## 出来ること

- サイトの要素をレイヤーとして選び、サイズ・色・フォント・間隔などを調整したり、テキストを編集したり、選択した部品に絞ったコードをClaude Codeへ渡して変更を依頼できる。変更はカードで確認でき、履歴から戻せるとREADMEは説明している。

## 目的・背景

- サイト全体をClaude Codeに読ませて編集箇所を探す手間を減らし、変更対象のコードを絞って依頼するためのClaude Codeスキル。README掲載のトークン数と時間は作者の小規模な計測値であり、独立した実測ではない。

## 依存関係

- Claude CodeとNode.jsが必要。変更依頼は利用者自身のClaude Codeを介してAnthropicへ送られる。

## 実行条件

- README記載の対応対象は、ビルド手順のないHTML/CSS/JSサイトなどとVite + React + TypeScript。Next.js、Astro、Nuxt、SvelteKit、Remix、Reactを使わないViteは未対応とされ、セットアップは読み書き前に停止すると説明されている。ローカルコンピューター上での利用を想定。READMEにNode.jsの最低バージョンは記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall手順に従い、`git clone https://github.com/bogdan239/uberdesigner-studio ~/.claude/skills/uberdesigner-studio` を実行する。続いてサイトのフォルダをClaude Codeで開き、`set up uberdesigner studio` と依頼する。

## 変更履歴

- 2026-12-27: 初回登録
