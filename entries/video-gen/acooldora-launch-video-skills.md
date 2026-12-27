---
name: "Launch Motion Library"
genre: "video-gen"
url: "https://github.com/acooldora/launch-video-skills"
repo: "acooldora/launch-video-skills"
license: "MIT"
stars: 44
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-08"
forks: 5
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 107096
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・品質に関する説明と作例は作者側の記載です。独立した再現性や実用上の効果は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131116750544466327"]
fetched_at: "2026-12-27T23:34:56.821388+00:00"
---

# Launch Motion Library

## 出来ること

- 製品URLと告知内容を入力し、サイトから名前・数値・引用を取得して、20秒・1920×1080・60 fpsのローンチ動画をRemotionコードで生成する手順を案内します。動画に使う情報を `site-facts.json` にまとめ、視聴者向け台本とショット計画を作成し、24種類のショットレシピや再利用可能なコンポーネントを利用します。自動チェックとフルサイズ・幅390 pxでのコンタクトシート確認を経て、MP4とRemotionソースなどを出力するとREADMEは説明しています。

## 目的・背景

- 製品サイトの情報に基づくローンチ動画を、決められた構成・ショット・検査手順に沿って作るためのAgent Skillです。比較動画や所要時間・費用の数値はREADMEに掲載された作者側の作例・報告で、独立検証された結果ではありません。

## 依存関係

- README記載のツールは、Node.js 18以降、Remotion 4（4.0.508でテストと記載）、ffmpegとffprobe、Python 3と `numpy`・`Pillow`、Google Chromeです。音楽ベッドと新しい効果音用の `ELEVENLABS_API_KEY` は任意とされています。

## 実行条件

- READMEはClaude CodeとClaude Opus 5.5で構築・テストしたと記載し、Agent Skillsを読むコーディングエージェントで利用できると説明しています。Claude Code向けの配置先として `~/.claude/skills/`、プロジェクト単位では `<project>/.claude/skills/` を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、リポジトリをスパース取得して `launch-motion-library` をエージェントのskillsフォルダーへコピーし、必要ツールを用意します。続いて `python3 regression/run-regression.py` で回帰チェックを実行し、製品URL・告知内容・出力先などをエージェントに伝えます。READMEには34/34チェック通過が期待値として記載されています。

## 変更履歴

- 2026-12-27: 初回登録
