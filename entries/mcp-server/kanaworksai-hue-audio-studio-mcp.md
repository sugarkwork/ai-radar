---
name: "Audio Studio MCP"
genre: "mcp-server"
url: "https://github.com/kanaworksai-hue/audio-studio-mcp"
repo: "kanaworksai-hue/audio-studio-mcp"
license: "MIT"
stars: 777
language: "Python"
created: "2026-10-18"
updated: "2026-12-11"
forks: 62
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 74
size_kb: 27564
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・生成結果の評価はリポジトリ作者の説明です。独立した性能検証は確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tetumemo/status/2132302086746558548"]
fetched_at: "2026-12-26T20:42:03.777522+00:00"
---

# Audio Studio MCP

## 出来ること

- READMEによると、Claude Code、Claude Desktop、CursorなどのMCPクライアントから、Stable Audio 3を使ったBGM・効果音の生成、音声の再スタイル、範囲再生成、延長、ループ処理、フェード、ラウドネス調整、WAV・OGG・FLAC形式への書き出しを行えます。オプションのYuE2による歌声付き楽曲生成も説明されています。これらはREADMEに記載された機能です。

## 目的・背景

- 作者は、MacまたはWindows PC上で音声生成をローカル実行し、クラウドサービスやAPIキーなしでMCPクライアントから利用するツールとして紹介しています。

## 依存関係

- READMEのクイックスタートではuv 0.9.20以降とffmpegが必要です。音声生成にはStable Audio 3のランタイムとモデルを使用します。WindowsではPyTorchのCUDAビルドを指定する手順があります。歌声付き生成には任意でYuE2をセットアップします。

## 実行条件

- README記載の対象はmacOS Apple Silicon（M1以降、RAM 16 GB推奨）またはNVIDIA GPU搭載Windows（VRAM 8 GB以上、現行ドライバー）です。Python 3.10〜3.13のバッジがあり、例示コマンドはPython 3.11を指定します。ディスク容量の目安はmacOS約8 GB、Windows約14 GBです。WindowsでStable Audio 3を使うには、Hugging Faceアカウントで対象モデルのライセンスに同意する必要があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvとffmpegを用意し、ターミナルでREADMEの環境別セットアップを実行します。macOSは `uvx --python 3.11 audio-studio-mcp setup`、Windowsは `uvx --python 3.11 --torch-backend cu126 audio-studio-mcp setup` です。セットアップ後、使用するMCPクライアントにサーバーを設定します。READMEはuvxが公開パッケージを取得して実行すると説明しています。

## 変更履歴

- 2026-12-26: 初回登録
