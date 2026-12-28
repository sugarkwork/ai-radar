---
name: "Kokoro Text to Speech MCP Server"
genre: "mcp-server"
url: "https://github.com/mberg/kokoro-tts-mcp"
repo: "mberg/kokoro-tts-mcp"
license: "Apache-2.0"
stars: 83
language: "Python"
created: "2025-03-23"
updated: "2025-09-12"
forks: 19
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 87
archived: false
flags: ["unverified"]
risk_notes: "READMEの例ではTTS_LANGUAGEがen-us。日本語音声の対応はREADMEから確認できない。READMEはkokoro-onnxのモデル重みとvoicesファイル、uv、MP3変換用ffmpegを案内している。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/achxvi/status/2137571782639099968"]
fetched_at: "2026-12-28T17:19:03.688394+00:00"
---

# Kokoro Text to Speech MCP Server

## 出来ること

- Kokoro Text to Speech MCPサーバー。MP3ファイルを生成し、設定によりS3へアップロードできる。README記載のTTS設定には音声、速度、言語があり、クライアントからテキストまたはファイルを指定して生成を依頼できる。

## 目的・背景

- Kokoro TTSをMCPサーバー経由で利用し、生成したMP3をローカルに保存、または任意でS3へアップロードする構成。READMEではHugging Face上のKokoro TTSを参照している。

## 依存関係

- READMEの設定手順はkokoro-onnx由来のkokoro-v1.0.onnxとvoices-v1.0.binを同じリポジトリ内に置くよう案内。起動例はuvを使用し、WAVからMP3への変換にはffmpegが必要と記載されている。

## 実行条件

- README記載の起動方法は `uv run mcp-tts.py`。MCP設定例では `uv --directory /path/toyourlocal/kokoro-tts-mcp run mcp-tts.py` を指定する。ローカルクライアント例は `python mcp_client.py --text "Hello, world!"`。S3を使う場合はバケット設定等が必要。

対応言語: READMEの既定値例はen-us。その他の対応言語一覧は示されていない。（出典: https://github.com/mberg/kokoro-tts-mcp）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをローカルに取得する。
2. READMEが案内するkokoro-v1.0.onnxとvoices-v1.0.binを同じリポジトリ内に配置する。
3. MCP設定または `.env` に音声・速度・言語などを設定する。S3を使う場合は認証情報とバケット等も設定する。
4. `uv run mcp-tts.py` で起動する。
5. `python mcp_client.py --text "Hello, world!"` または `--file` でテキストを送る。

## 変更履歴

- 2026-12-28: 初回登録
