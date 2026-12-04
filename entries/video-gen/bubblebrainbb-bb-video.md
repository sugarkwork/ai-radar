---
name: "BB Video"
genre: "video-gen"
url: "https://github.com/BubbleBrainBB/BB-Video"
repo: "BubbleBrainBB/BB-Video"
license: "MIT"
stars: 244
language: "JavaScript"
created: "2026-10-05"
updated: "2026-11-28"
forks: 50
open_issues: 1
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 73
size_kb: 80185
archived: false
flags: ["unverified"]
risk_notes: "READMEでは中国語と英語をfully tunedとし、その他の言語はedge-ttsの音声で動作すると説明しているが、具体的な対応言語や日本語での動作条件は確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/IkuzoDAO/status/2128405317230961139"]
fetched_at: "2026-12-03T10:17:22.814103+00:00"
---

# BB Video

## 出来ること

- ナレーション、絵コンテ、音声、音楽、効果音、レイアウトを含む動画をコードで作成し、MP4とカバー画像を出力する。解説動画やWebサイト・アプリ・ソフトウェアのプロモ動画を想定し、16:9と9:16、43種類のスタイルに対応するとREADMEに記載。レンダリング前のlintとレンダリング後のフレーム検査も説明されている。

## 目的・背景

- 編集アプリやストック映像を使わず、利用者がスタイルを指定し、エージェントが動画の構成・素材作成・レンダリングを担うスキルとして紹介されている。

## 依存関係

- READMEの要件欄へのリンクは示されているが、添付されたREADME本文の範囲では具体的な実行依存関係を確認できない。

## 実行条件

- README記載の導入手順は `npx skills add BubbleBrainBB/BB-Video`。初回実行前に要件を確認するよう案内されている。音声合成にはedge-ttsを使用すると記載されている。

対応言語: 動画の言語は依頼の言語に従うとREADMEは説明し、中国語と英語はfully tuned、その他はedge-ttsの音声で動作すると記載。具体的な言語一覧や言語別の条件は不明。（出典: https://github.com/BubbleBrainBB/BB-Video）
日本語対応: 日本語は「その他の言語」に含まれる扱いで、edge-ttsの音声を使えば動作するとREADMEは述べる。日本語固有の調整や動作条件は記載されていない。（出典: https://github.com/BubbleBrainBB/BB-Video）

## 最短手順

- `npx skills add BubbleBrainBB/BB-Video` で `bb-video` スキルを導入し、エージェントに作りたい動画を依頼する。エージェントが事実・ナレーション・絵コンテを先に提示し、その後に音声作成、描画、レンダリングを行い、`videos/<name>/out/` に出力するとREADMEに記載。

## 変更履歴

- 2026-12-04: 初回登録
