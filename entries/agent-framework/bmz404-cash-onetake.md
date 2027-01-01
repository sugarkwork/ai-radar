---
name: "Cash-OneTake"
genre: "agent-framework"
url: "https://github.com/bmz404/Cash-OneTake"
repo: "bmz404/Cash-OneTake"
license: "MIT"
stars: 9
language: "Python"
created: "2026-12-31"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 60
archived: false
flags: ["unverified"]
risk_notes: "GPU性能、各オプションツールの実際の動作、処理時間や出力品質は独立検証されていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yttySs/status/2138880399405441255"]
fetched_at: "2027-01-01T06:45:19.416077+00:00"
---

# Cash-OneTake

## 出来ること

- READMEでは、トピック・記事・台本から30秒の短尺から10分の解説動画を制作するAIエージェント向けワークフローとして説明されています。透明なデジタル人物または実写の背景除去、Blender 3D VFX、HyperFramesによるコード駆動編集、任意のオリジナル楽曲制作を組み合わせます。Blenderがない場合はHyperFramesの2.5D/CSS 3Dに切り替えるとREADMEに記載されています。

## 目的・背景

- READMEは、生成動画で文字や数字の誤りがあると映像全体を作り直す問題と、従来の映像編集やクロマキー処理の学習負担を挙げ、フレーム単位で編集できる制作ソフトをエージェントから統括する目的を説明しています。

## 依存関係

- ローカルレンダリングの必須要件としてNode.js 22以降、FFmpeg、Python 3.10以降、numpy、Pillow、scipyを記載。リップシンク調整と音声QAにはfaster-whisperが必要です。Blender 5.xとNVIDIAまたはApple GPU、cinema-skill、Higgsfield CLI、音声エンジン、ReelCueは任意項目として記載されています。

## 実行条件

- インストール例は `npx -y skills add bmz404/Cash-OneTake -g --all`。READMEではClaude Code、Codex、Antigravity、Cursorなど互換エージェントへのグローバル導入を案内しています。ローカルレンダリングには上記のNode.js、FFmpeg、Python依存パッケージが必要です。Blenderが利用できない場合の2.5D/CSS 3DフォールバックもREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のnpxコマンドでスキルを導入。2. エージェントにCash-OneTakeで動画を作るよう依頼。3. 台本・構成と3D量、音声・人物画像・3D静止画、完成映像の3段階の確認を行う。4. READMEの概要では、並行して人物映像とBlender 3Dを制作し、HyperFramesで組み立ててフレームQAを行う。

## 変更履歴

- 2027-01-01: 初回登録
