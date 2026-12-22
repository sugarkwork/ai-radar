---
name: "astra-animation"
genre: "3d-motion"
url: "https://github.com/systoai-design/astra-animation"
repo: "systoai-design/astra-animation"
license: "unknown"
stars: 264
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
forks: 20
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 20761
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンス条件の明示がなく、利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135223810211360926"]
fetched_at: "2026-12-22T08:35:06.557608+00:00"
---

# astra-animation

## 出来ること

- 動画制作エージェント向けのSKILL.md形式のスキルです。新規の製品動画制作、既存動画のレビュー・修正、レンダーの続行を案内します。READMEは、シーン間でオブジェクトや動線を引き継ぐこと、カメラ・キャラクター・効果を共通の映像時間に合わせること、音楽の拍に動きを合わせること、納品前にフレームやレンダーのつなぎ目を確認することを機能・制作方針として説明しています。これらはREADMEの記述で、独立した効果測定ではありません。

## 目的・背景

- READMEによると、作者は本スキルを使って97.5秒のブランド映像「Everyone Gets a Team」を制作したと述べています。これは作者の報告です。

## 依存関係

- スキル本体はSKILL.mdを含むフォルダーとして導入します。README記載の付属スクリプトでは、motion.mjsとレッスンにNode.js 18以降（レッスンはthree.js 0.180.0を導入）、check_film.pyにPython 3・FFmpeg・FFprobe（--motion-reference利用時はNumPy）、mix_film.pyとspeak_film.pyにPython 3・NumPy・SciPy・SoundFile・pyloudnormが必要です。ナレーションにはkokoro-onnxとKokoro v1.0のモデルファイルも必要です。render_lesson.pyにはPython・Playwright・Chrome・FFmpegが必要です。

## 実行条件

- READMEでは、Claude Code、Codex、Antigravity、およびSKILL.md形式のスキルを読み込むエージェントで利用できるとしています。各エージェント向けの導入コマンドも掲載されています。映像制作にはthree.jsとヘッドレスChrome、またはBlenderを使うことが多いと記載されていますが、スキルはどちらにも限定されません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リポジトリを、利用するエージェントがスキルを読み込む場所へ配置します。Codexの場合の例は `git clone https://github.com/systoai-design/astra-animation ~/.agents/skills/astra-animation` です。2. README掲載の開始プロンプトを使い、製品動画の制作、既存カットのレビュー、またはレンダー続行を依頼します。3. 複雑な動きでは、時刻・動作・視点・カメラ・音・シーン間の引き継ぎを記したビートシートを作るようスキルが案内します。4. 納品前にフレーム数、時刻、レンダー区間のつなぎ目などを確認します。手順と確認項目は公式READMEの説明に基づきます。

## 変更履歴

- 2026-12-22: 初回登録
