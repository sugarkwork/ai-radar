---
name: "qiaomu-deepseek-api"
genre: "agent-framework"
url: "https://github.com/joeseesun/qiaomu-deepseek-api"
flags: ["unverified"]
risk_notes: "READMEはツール利用料が発生する場合があると記載していますが、料金、対象モデル別の条件、利用上限はこの資料から確認できません。音声の実測例は作者がREADMEで述べたもので、独立した動作確認ではありません。"
repo: "joeseesun/qiaomu-deepseek-api"
stars: 28
forks: 2
open_issues: 0
size_kb: 6350
language: "Python"
created: "2026-11-14"
updated: "2026-11-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2124918903134408737"]
fetched_at: "2026-12-27T15:59:03.256113+00:00"
---

# qiaomu-deepseek-api

## 出来ること

- READMEによると、DeepSeek APIを使うAgent SkillとPython CLIで、検索・ウェブページ取得、ファイルへの質問、OCR、音声文字起こし、音声合成を行えます。Flash対話ツールによる深度検索、リンク読取、画像検索も挙げられています。これらはREADMEの説明であり、独立した動作確認はしていません。

## 目的・背景

- READMEは、PDF、録音、ウェブページの処理に別々のツールを使う手間をまとめる目的を説明しています。

## 依存関係

- README記載では、インストールコマンドにNode.js/npm、実行にPython 3.10以降が必要で、Pythonパッケージの追加インストールは不要です。ネットワーク接続と利用者自身のDeepSeek API Keyが必要です。

## 実行条件

- READMEによると、Agent Skills対応ツールで利用します。API Keyはホストの秘密情報設定からDEEPSEEK_API_KEYとして渡すか、README記載のCLI setupコマンドで設定します。入力内容はDeepSeekへ送信され、ツール利用料が発生する場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`npx skills add joeseesun/qiaomu-deepseek-api`でSkillを追加し、DeepSeek API Keyを設定して利用するものです。CLI例として、`python3 scripts/deepseek_api.py search 'DeepSeek API site:api-docs.deepseek.com' --count 3`、`python3 scripts/deepseek_api.py ask-file report.pdf --prompt '列出三项关键数字'`、`python3 scripts/deepseek_api.py tts --text '你好，欢迎收听。' --voice stella --output demo.wav`が示されています。

## 変更履歴

- 2026-12-27: 初回登録
