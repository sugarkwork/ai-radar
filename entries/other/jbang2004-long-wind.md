---
name: "Long Wind"
genre: "other"
url: "https://github.com/jbang2004/long-wind"
repo: "jbang2004/long-wind"
license: "unknown"
stars: 137
language: "JavaScript"
created: "2026-09-26"
updated: "2026-11-29"
forks: 53
open_issues: 4
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 9
size_kb: 117311
archived: false
flags: ["unverified"]
risk_notes: "READMEの制作経緯・性能改善・テスト数などは作者の記述で、独立した実測や再現確認は未確認。ソースコードはMITと記載されているが、第三者製アセットは個別ライセンスで、キャラクターモデルとMixamoモーションはMIT対象外とされている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124495615107190900"]
fetched_at: "2026-12-27T01:55:36.132083+00:00"
---

# Long Wind

## 出来ること

- three.js / WebGLで動作するブラウザー向け武侠アクションゲーム。草原、雨の竹林、灯籠のある運河沿いの町の3章を収録。軽攻撃・重攻撃、連撃、ガード・パリィ、回避、架勢崩し、処刑、剣気などの戦闘要素がREADMEに記載されている。地形・植生・町・天候・市民は手続き生成、音楽や効果音などはWebAudioでリアルタイム合成と説明されている。

## 目的・背景

- 作者の説明では、Claude Code（Opus 5.5）に中国語で要望を伝え、AIが設計・実装・デバッグ・テスト・最適化を担当。人間は方向性の指定、試遊とフィードバック、参考動画の提供などを行った。制作期間やAIの作業時間は作者が示した記録に基づく説明。

## 依存関係

- READMEは実行時依存をthree.jsのみと説明。開発・ビルド用の依存関係の詳細は、添付READMEの記載範囲では確認できない。

## 実行条件

- ブラウザーで遊べ、インストール不要とREADMEに記載。ローカル実行は `npm install` の後に `npm run dev`。デスクトップ版ChromeまたはEdgeを推奨し、独立GPUが望ましいとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- オンライン版はREADMEの「Play in browser」リンクから起動。ローカルではリポジトリで `npm install`、続けて `npm run dev` を実行する。操作はWASDで移動、マウスで視点、左クリックで斬撃、右クリックでガード、Spaceで回避。

## 変更履歴

- 2026-12-27: 初回登録
