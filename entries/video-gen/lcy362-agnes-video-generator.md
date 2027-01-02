---
name: "Agnes Video Generator"
genre: "video-gen"
url: "https://github.com/lcy362/agnes-video-generator"
flags: ["unverified"]
risk_notes: "Agnes AI APIキーの取得条件、共有キューの待ち時間、1分あたりの利用上限は添付READMEで確認できません。投稿にあるこれらの数値・条件は未確認です。READMEはWeb版とセルフホスト版を区別しており、投稿の「自ホスト型ウェブアプリ」がどちらを指すかは明確でありません。"
repo: "lcy362/agnes-video-generator"
stars: 1575
forks: 520
open_issues: 12
size_kb: 74996
language: "Python"
created: "2026-06-12"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 66
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/joganicpe/status/2139136102888063276"]
fetched_at: "2027-01-02T01:30:38.608726+00:00"
---

# Agnes Video Generator

## 出来ること

- READMEによると、Agnes Video 2.5 Flashを使い、テキストまたは画像から4〜12秒・720Pの動画を生成できます。複数ショットの物語、AIによる脚本作成、TTSナレーション、自動字幕、最大8枚の参照画像、開始・終了フレームにも対応すると説明されています。これらはREADMEの機能説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEは、クラウド上でAI処理を行い、高性能GPUなしで動画を作れるプロジェクトとして紹介しています。Web版とセルフホスト版は別の提供形態です。

## 依存関係

- セルフホスト版のREADMEにはPython 3.10以上とあります。導入方法としてnpx、Docker、start.shを案内し、Dockerおよびnpm導入ではffmpegを同梱すると記載しています。動画生成にはAgnes AIのAPIキーが必要と説明されています。

## 実行条件

- READMEは通常のノートPCで利用でき、専用GPUは不要と説明しています。Web版はブラウザーから利用する形、セルフホスト版はローカル環境への導入が必要です。対応OSの具体的な一覧やAPIキーの取得条件は、確認できたREADME部分からは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セルフホスト版はREADMEにあるnpx、Docker、またはstart.shの導入方法を選び、Web UIから操作します。Web版は公式サイトを開き、無料のAgnes AI APIキーを入力して使う手順が案内されています。APIキーの取得条件や利用上限は未確認です。

## 変更履歴

- 2027-01-02: 初回登録
