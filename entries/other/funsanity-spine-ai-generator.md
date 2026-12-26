---
name: "Spine AI Generator"
genre: "other"
url: "https://github.com/funsanity/Spine-AI-Generator"
repo: "funsanity/Spine-AI-Generator"
license: "Apache-2.0"
stars: 278
language: "JavaScript"
created: "2026-09-20"
updated: "2026-11-03"
forks: 39
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 22201
archived: false
flags: ["unverified"]
risk_notes: "機能、品質、速度に関する説明はリポジトリREADMEの記述で、独立した動作確認は未実施。入力画像や設定による再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132347354183344589"]
fetched_at: "2026-12-26T18:57:28.010399+00:00"
---

# Spine AI Generator

## 出来ること

- READMEによると、2Dイラストを部品に分割し、骨格・メッシュ・ウェイトを生成して、Spine編集用プロジェクトや複数の対象形式へ書き出すローカルツール。READMEは「一键出成品动画」ではなく、後から編集するための工程の出発点を作るものと説明している。

## 目的・背景

- 立ち絵を手作業で部品分けし、Spineで骨格やウェイトを設定する工程を自動化する目的。READMEは、部品境界が明瞭で遮蔽関係が分かりやすい画像に向き、細かな交差や半透明部分では手作業の仕上げが必要になる場合があると説明している。

## 依存関係

- README記載の必須要件はNode.js 20以上とビジョンモデルAPIキー。ピクセル単位の分割には任意でMobileSAMまたはSAM 3、遮蔽部分の補完には任意で画像生成モデル、.spine工程の生成には任意でSpine 4.xエディターを使う。

## 実行条件

- READMEの手順は `npm install`、APIキー設定、`npm run web` の順。Python環境は基本フローには不要。SAM 3を使う場合はPython 3.10以上が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、依存関係をインストールし、`.env`またはWeb画面でAPIキーを設定して `npm run web` を実行する。画面で画像をアップロードし、部品構造や回転中心を含む指示、出力先を指定して生成・確認・書き出しを行う。

## 変更履歴

- 2026-12-26: 初回登録
