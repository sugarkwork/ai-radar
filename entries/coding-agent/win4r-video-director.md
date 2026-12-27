---
name: "video-director"
genre: "coding-agent"
url: "https://github.com/win4r/video-director"
repo: "win4r/video-director"
license: "MIT"
stars: 628
language: "Python"
created: "2026-10-28"
updated: "2026-12-01"
forks: 70
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 21
size_kb: 34327
archived: false
flags: ["unverified"]
risk_notes: "README記載の評価は各構成につき各ブリーフ1回の結果で、README自身が方向性の参考として扱うよう記載している。キャラクター・イラスト動画、修正、ライブページ向けの指針は評価されておらず、他モデルとの統制比較も示されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2124792822322823539"]
fetched_at: "2026-12-27T10:29:39.678468+00:00"
---

# video-director

## 出来ること

- Claude Codeで短い動画をコードとして制作するための指示・QAスキル。HTML、Canvas、SVG、Three.js、GSAP、Remotion等でアニメーションを作り、フレーム単位でMP4へレンダリングするワークフローを案内する。タイムライン検証スクリプトと動画QAスクリプトを収録し、文字サイズ・コントラスト、冒頭フレーム、フラッシュ、カット、フリーズ、ループ接続、音量、無音などを測定する。

## 目的・背景

- READMEによると、Claude Opus 5.5を監督役兼コーディングエージェントとして想定し、制作を計画、実装、レンダリング、検査、修正の段階に分ける。これはモデルやホスト型動画生成サービスではなく、利用可能なコード実行・レンダリング環境に出力が依存する指示とQAのスキル。READMEの評価表は著者による限定的な評価報告であり、一般的な品質向上や他モデルとの比較を確立するものではない。

## 依存関係

- QAスクリプトにはffmpeg/ffprobeとPython 3、numpy、Pillowが必要。HTML動画のレンダリングにはNodeとPlaywright、Chromiumが必要で、Remotionを使う選択肢もある。ナレーション確認用のfaster-whisperは任意。音声合成には任意のTTSを利用する。

## 実行条件

- READMEはClaude CodeでClaude Opus 5.5を選択する構成を推奨し、他の対応力のあるコーディングエージェントもワークフローを利用できるとしている。モデル以外の動作は利用できるコード実行・レンダリングツールに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、内側のvideo-directorフォルダを`~/.claude/skills/`またはプロジェクトの`.claude/skills/`へコピーする。Claudeアプリでは内側のフォルダをzip化してカスタムスキルとしてアップロードする。Claude CodeでClaude Opus 5.5を選び、自然文で動画 brief を依頼する。QAは`python3 video-director/scripts/check_timeline.py timeline.json`と`python3 video-director/scripts/qa_video.py film.mp4 --out qa/ --beats timeline.json`で実行できる。

## 変更履歴

- 2026-12-27: 初回登録
