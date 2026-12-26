---
name: "ナレーション動画メーカー"
genre: "video-gen"
url: "https://github.com/FURUYAN1234/gemini-narration-studio"
repo: "FURUYAN1234/gemini-narration-studio"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-10-03"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 46
commit_cadence: "daily"
commits_90d: 94
size_kb: 50933
archived: false
flags: ["unverified"]
risk_notes: "Blender描画はProfessional以上の3D背景で使うとREADMEに記載されています。配布素材自体の利用条件や個々の外部サービスの詳細条件は、今回確認したREADMEの範囲では確定できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:29:42.918756+00:00"
---

# ナレーション動画メーカー

## 出来ること

- 参考資料や台本から、Windows上で日本語ナレーション、字幕、画像、動き、自動BGMを含む16:9動画を制作できます。READMEによると、Standardは字幕・ナレーション・持ち込み素材・BGM、Professional以上は3D背景などを扱います。新規の映像制作ではナレーションにGemini TTS、伴奏にACE-Stepを使うと説明されています。

## 目的・背景

- 商品紹介、活動報告、学習用解説などを手持ちの写真や文章から制作する用途がREADMEに記載されています。図解の種類として比較、手順、数字強調、棒グラフが挙げられています。

## 依存関係

- AIナレーションのAPI機能にはインターネット接続と、選択したGeminiまたはOpenAI事業者のAPIキーが必要です。自動作曲には同じPC上のComfyUI（127.0.0.1:8188）とACE-Step 1.5 Turboチェックポイント `ace_step_1.5_turbo_aio.safetensors` が必要です。Professional以上で3D背景を描画する場合はWindows x64用Blender 4.5 LTSが必要です。

## 実行条件

- READMEの案内ではWindows 10/11 x64で実行します。リポジトリのZIP全体を展開し、`start_narration_studio.bat` を起動します。ランチャーが不足しているNode.js/npmを準備するとされています。AI API機能にはインターネット接続と選択した事業者のAPIキーが必要で、API料金は別途です。

対応言語: Japanese narration is explicitly described. The README excerpt does not establish the full set of supported input and output languages.（出典: https://github.com/FURUYAN1234/gemini-narration-studio）
日本語対応: Japanese narration is explicitly supported; this evidence does not establish all language capabilities for other functions.（出典: https://github.com/FURUYAN1234/gemini-narration-studio）

## 最短手順

- READMEの手順に従い、Windows用ローカルアプリZIPをダウンロードして全体を展開し、`start_narration_studio.bat` をダブルクリックします。AIナレーションを使う場合はGeminiまたはOpenAIを選び、APIキーを用意します。3D背景や自動作曲を使う場合は、それぞれREADME記載のBlenderまたはComfyUIとチェックポイントの条件を満たします。

## 変更履歴

- 2026-12-26: 初回登録
