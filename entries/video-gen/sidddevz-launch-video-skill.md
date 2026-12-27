---
name: "launch-video-skill"
genre: "video-gen"
url: "https://github.com/SiddDevZ/launch-video-skill"
repo: "SiddDevZ/launch-video-skill"
license: "MIT"
stars: 119
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-26"
forks: 6
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 6257
archived: false
flags: ["unverified"]
risk_notes: "動画生成の品質や再現性は独立に確認されていない。READMEの記載に基づく。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/q970270495/status/2137152765621305677"]
fetched_at: "2026-12-27T14:17:44.320512+00:00"
---

# launch-video-skill

## 出来ること

- 製品向けの7秒ローンチ動画を生成するエージェント用スキル。ブランドに合わせた画像・シーンを組み立て、複数案から選んだ動画を音付きMP4で出力する。ロゴは中央に固定し、カットごとに効果音を付ける構成と説明されている。

## 目的・背景

- 製品の世界観に合わせたローンチ動画を作ることを目的とする。色、印刷表現、形、リズム、エンディング、音、シーンなどを毎回変えられ、seedを指定すると同じ動画を再現できるとREADMEに記載。

## 依存関係

- Node.js 20以上、Google Chrome、ffmpegが必要。初回にエージェントがplaywright-coreをインストールするとREADMEに記載。

## 実行条件

- Claude Codeおよびskill形式を読む他のエージェント向け。`npx skills add SiddDevZ/launch-video-skill`で導入するか、`skills/launch-video`を`~/.claude/skills/`へコピーする。手動実行は`node skills/launch-video/scripts/film.mjs`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルを導入し、「製品のローンチ動画を作って。サイトとロゴはこちら」のように依頼する。ブランドや好みについての質問に答え、提示された2〜3案から選ぶとMP4がレンダリングされる。

## 変更履歴

- 2026-12-27: 初回登録
