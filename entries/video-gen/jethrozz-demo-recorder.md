---
name: "Demo Recorder"
genre: "video-gen"
url: "https://github.com/jethrozz/demo-recorder"
repo: "jethrozz/demo-recorder"
license: "MIT"
language: "Python"
created: "2026-06-19"
updated: "2026-06-19"
archived: false
flags: ["unverified"]
risk_notes: "提示された元投稿抜粋は年末のAI無料枠告知で、このリポジトリとの関係は抜粋から確認できません。READMEでは日本語ナレーション対応を確認できません（非対応とは断定できません）。"
stars: 1
forks: 0
open_issues: 0
size_kb: 23
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ONANIDEVIL/status/2136619542185189582"]
fetched_at: "2026-12-26T04:22:55.062492+00:00"
---

# Demo Recorder

## 出来ること

- Playwrightを使ってブラウザー製品デモの操作手順を作成し、無音WebMを録画できます。ffmpegが利用できる場合はMP4へ変換でき、中国語の音声合成、中英字幕の映像への焼き込み、SRT出力にも対応するとREADMEに記載されています。

## 目的・背景

- 機能紹介、テスト手順、製品リリース説明など、再現可能なブラウザーデモを録画するためのCodex Skillです。

## 依存関係

- README記載の要件はPython 3、対象プロジェクト内のNode.jsとPlaywrightです。MP4変換・メディア検査にはffmpegとffprobe、Xiaomi MiMoのナレーションにはMIMO_API_KEYが必要です。

## 実行条件

- CodexのSkillsディレクトリにdemo-recorderとして配置して利用します。録画の厳格な事前確認には、対象プロジェクトでPlaywrightを解決できる必要があります。READMEは合成テストデータの利用を推奨し、機密のナレーション文をMiMo TTSへ送る前に確認するよう記載しています。

対応言語: READMEで明記されている音声合成の出力は中国語。字幕は中国語と英語の二言語と記載されています。ほかの言語の対応範囲は不明です。（出典: https://github.com/jethrozz/demo-recorder）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをCodexのSkillsディレクトリへdemo-recorderとして複製し、Codexに「Use $demo-recorder to script a browser demo with Playwright...」のように依頼します。READMEには、WebM録画、任意のTTSと字幕、可能な場合のMP4変換、成果物の返却を依頼する例があります。

## 変更履歴

- 2026-12-26: 初回登録
