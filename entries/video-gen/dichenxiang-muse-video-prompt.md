---
name: "Muse Video Prompt v2.0"
genre: "video-gen"
url: "https://github.com/dichenxiang/muse-video-prompt"
flags: ["unverified"]
risk_notes: "unverified。README記載の手順に基づく紹介。実用性・再現性は未確認。Muse4AI経由の生成能力は利用環境に依存する。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "dichenxiang/muse-video-prompt"
stars: 55
forks: 8
open_issues: 0
size_kb: 196
language: "Python"
created: "2026-11-02"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Cameronuw5t/status/2134833918503526878"]
fetched_at: "2026-12-21T08:19:52.556020+00:00"
---

# Muse Video Prompt v2.0

## 出来ること

- Muse Video 2向けの中英プロンプト作成、4〜30秒の多ショット構成や長回しの設計、画像・動画・音声参照の指定、参考動画の分析を支援する。READMEでは三段階のレビューと分鏡の連続性検査を説明している。

## 目的・背景

- 映像の構図、演技、カメラ動作、音声、時間配分を整理し、動画生成用の指示にまとめる。モデルが指定した時刻や演出を正確に実行する保証はない。

## 依存関係

- 動画のフレーム整理にはPython 3、FFmpeg、FFprobe、Pillowが必要。連続ショットのフレーム抽出・比較にはFFmpegとFFprobeを使用する。自動生成は設定済みのMuse4AI MCPサービスまたはローカルREST接口を利用できる。

## 実行条件

- Agent Skills対応ツールのskillsディレクトリに配置する。動画の視覚的な理解には画像を閲覧できるアシスタントが必要。自動生成にはMuse4AI側でのMuseへのログインと安全な認証設定が必要。生成時間や参照素材の利用条件は製品・画面に依存する。OSの対応範囲はREADMEに明記されていない。

対応言語: プロンプトの出力は中国語と英語。その他の自然言語の対応範囲は不明。（出典: https://github.com/dichenxiang/muse-video-prompt）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをCodexなら `~/.codex/skills/muse-video-prompt/` に配置する。
2. 会話で `$muse-video-prompt` を呼び出し、映像の要望を伝える。
3. 質問に回答する。残りを任せる場合は「剩下全部你决定」と伝える。READMEによれば中英のプロンプトが出力される。
4. 必要に応じて `python scripts/validate_storyboard.py plan.json` で分鏡の時長と宣言済みの連続性を検査する。
5. 参考動画を分析する場合は `python scripts/analyze_video.py <動画ファイル> --out <新しい空ディレクトリ>` を使用する。

## 変更履歴

- 2026-12-22: 初回登録
