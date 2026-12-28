---
name: "AI UGC Ad Kit"
genre: "video-gen"
url: "https://github.com/flowith-ai/ai-ugc-ad-kit"
repo: "flowith-ai/ai-ugc-ad-kit"
license: "unknown"
stars: 17
language: "Python"
created: "2026-12-09"
updated: "2026-12-18"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 91811
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130994729156235401"]
fetched_at: "2026-12-28T01:38:31.381189+00:00"
---

# AI UGC Ad Kit

## 出来ること

- キャラクター200人分の設定画像・人物情報・生成プロンプトと、商品カテゴリ20種などを含む広告用プロンプト1,000件を提供。プロンプトには首フレーム用、画像から動画を生成する用、口播の各要素がある。サンプル広告の字幕、AIラベル、カット、クロスフェード、音量調整、QCをコードで処理する構成もREADMEに記載。

## 目的・背景

- UGC風のAI動画広告を作るための素材・プロンプト・サンプルレンダリングコードをまとめたキット。READMEでは人物と例示ブランドが架空であると説明し、広告へのAI生成表示、架空の顧客レビュー禁止、実際の商品情報の使用などを案内している。

## 依存関係

- サンプルのレンダリングにはNode.js 18以上、ffmpeg、Python 3、numpy、ローカルのChromeまたはChromiumが必要。split_boards.pyにはPillowも必要。README記載の手順ではnpm installとPythonパッケージのインストールを行う。

## 実行条件

- READMEにはサンプル広告の組み立て、字幕・AIラベル等のレンダリング、QCのコマンド例がある。出力比率は9:16、1:1、16:9、字幕言語は英語と中国語として記載されている。実機での実行・出力品質は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのワークフローは、プロンプトを選び、対応カテゴリのキャラクターを選択し、設定画像とfirst_frame_promptから首フレームを作り、video_promptを使って画像から動画を生成する流れ。サンプルをレンダリングする場合は依存関係を準備し、assemble_xfade.py、render.mjs、qc.pyを順に実行する。

## 変更履歴

- 2026-12-28: 初回登録
