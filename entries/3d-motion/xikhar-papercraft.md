---
name: "papercraft"
genre: "3d-motion"
url: "https://github.com/xikhar/papercraft"
repo: "xikhar/papercraft"
license: "MIT"
stars: 5063
language: "JavaScript"
created: "2026-11-21"
updated: "2026-12-20"
forks: 500
open_issues: 3
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 17
size_kb: 17943
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134924079996317904"]
fetched_at: "2026-12-21T13:24:39.698517+00:00"
---

# papercraft

## 出来ること

- エージェントに紙の切り絵や折り目を使ったポップアップ表現の制作手法を提供する。READMEではゲーム、Webページ、アニメーション、動画の制作を対象とし、静止画やMP4の書き出しも説明している。

## 目的・背景

- 厚みのある紙片、折り目、影、マクロレンズ風の描写を組み合わせ、撮影した紙模型のような画面を設計する。作者は制作済みのthree.jsゲームから得た手法と数値を収録したと説明している。

## 依存関係

- 3Dテンプレートはthree.js、2DテンプレートはCanvasを使用する。メディア生成は任意で、持ち込み素材やローカル・ホスト型モデルを利用する方法も説明されている。モデルアカウントは必須ではないとREADMEに記載されている。

## 実行条件

- Agent Skills対応エージェントを使用する。READMEはClaude Code、Codex、Cursor、Gemini CLI、OpenCodeを例示している。OSやランタイムの必須バージョンは添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add xikhar/papercraft` で導入する。手動の場合は `skills/papercraft/` をエージェントのskillsフォルダーにコピーする。
2. 例として「港町が地面から折り起こされる小さなthree.jsシーンを作成」と依頼する。
3. 作例はローカルの `skills/papercraft/assets/gallery/index.html` で閲覧できる。

## 変更履歴

- 2026-12-22: 初回登録
