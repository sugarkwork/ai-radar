---
name: "claude-real-video (CRV)"
genre: "agent-framework"
url: "https://github.com/HUANGCHIHHUNGLeo/claude-real-video"
repo: "HUANGCHIHHUNGLeo/claude-real-video"
license: "MIT"
stars: 2485
language: "Python"
created: "2026-06-30"
updated: "2026-12-15"
forks: 220
open_issues: 2
commits_30d: 21
commit_cadence: "daily"
commits_90d: 28
size_kb: 140564
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cryptowluha/status/2132179698633568379"]
fetched_at: "2026-12-27T02:28:04.314445+00:00"
---

# claude-real-video (CRV)

## 出来ること

- 動画をシーン変化に応じたキーフレームに分け、近似重複を除去してフレーム時刻を付けます。Whisperによるタイムスタンプ付き文字起こし、元動画の指定区間からの追加フレーム取得、音声区間の抽出も案内されています。MCPサーバー経由でエージェントから追読できます。動画の処理はローカルで行うとの説明ですが、MCPクライアントが返却された画像・音声・テキストをモデル提供元へ送る場合があります。

## 目的・背景

- 動画をフレームと文字起こしに変換し、動画を直接扱えないエージェントでも内容を確認したり、時刻を指定して細部を再確認したりできるようにするツールとしてREADMEで紹介されています。

## 依存関係

- READMEの基本導入例は `pip install "claude-real-video[whisper]"`。追加機能では、`--text-anchors` に字幕ファイルまたは埋め込み字幕トラック、`--speakers` に追加の `speakers` extras が必要と記載されています。READMEは一部の詳細な依存パッケージ一覧を示していません。

## 実行条件

- Python 3.10以上。READMEではffmpegの事前インストールが必要とされています。基本的なCLI利用はAPIキー・アカウント不要との説明です。動画処理はローカルで実行されますが、MCPクライアントからモデル提供元へデータが送られる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install "claude-real-video[whisper]"` を実行し、`npx skills add HUANGCHIHHUNGLeo/claude-real-video` で対応エージェントにスキルを追加。エージェントに動画リンクを渡して質問します。CLIだけなら `crv "<url>"`。区間の再確認は `crv read demo.mp4 --from 1:12 --to 1:15 --fps 4 --audio -o detail`、音声だけなら `crv listen demo.mp4 --from 1:12 --to 1:15 -o sound` の例がREADMEにあります。

## 変更履歴

- 2026-12-27: 初回登録
