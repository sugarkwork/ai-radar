---
name: "vox-explainer"
genre: "coding-agent"
url: "https://github.com/CK42BB/vox-explainer-skill"
repo: "CK42BB/vox-explainer-skill"
license: "MIT"
stars: 297
language: "unknown"
created: "2026-07-11"
updated: "2026-07-11"
forks: 40
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 17
archived: false
flags: ["unverified"]
risk_notes: "READMEの費用目安（60秒動画あたり約3〜8ドル）は2026年7月時点のAtlas Cloud価格に基づく記載で、現行価格や実際の生成費用は未確認。配布手順のclone URLはYOURUSERを含むため、README記載のままでは有効な導入先を示していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lumenxbt/status/2123898750494019842"]
fetched_at: "2026-11-22T14:28:06.155473+00:00"
---

# vox-explainer

> 出典の確認日時: 2026-11-22 14:27 UTC ～ 2026-11-22 14:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeのスキルとして、トピックの入力から解説動画を制作する。台本、ナレーション、キーフレーム画像、アニメーション、音楽を生成し、字幕・音声ミックスを含むMP4をローカルで組み立てる。READMEはAtlas Cloudの統合APIで生成し、ffmpegで組み立てる構成を説明している。

## 目的・背景

- README記載の設計上の工夫は、ナレーションを先に生成・計測して各ビートの長さを決めること、基準となる画像で映像の見た目を揃えること、モーションの制約を設けること、プロジェクトファイルに状態を保存して個別ビートの再生成を可能にすること。これらはREADMEで説明された設計であり、独立した品質評価ではない。

## 依存関係

- READMEでは、Claude Code、Atlas Cloud APIキー、ffmpegとffprobe（libass対応）、Python 3.10以上、およびPythonのrequestsを要件としている。

## 実行条件

- READMEによると、生成にはATLASCLOUD_API_KEYが必要で、Atlas CloudのAPIを通じて音声・画像・動画・音楽を生成する。動画の組み立てはローカルのffmpegで行う。必要なモデル名としてxAI TTS、Seedream 5.0 Pro、Gemini Omni Flash、MiniMax Music 2.6がREADMEの処理図に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの使用例では、Claude Codeを開いて作りたい題材と動画の長さを依頼する。インストール例は~/.claude/skillsへのgit cloneだが、記載されたURLにYOURUSERが含まれており、そのコマンドのまま有効かは確認できない。

## 変更履歴

- 2026-12-05: 初回登録
