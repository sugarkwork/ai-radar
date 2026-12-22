---
name: "H3-tela Studio"
genre: "video-gen"
url: "https://github.com/FX-FeiHou/H3-tela-Studio"
repo: "FX-FeiHou/H3-tela-Studio"
flags: ["unverified"]
risk_notes: "投稿にあるクラウド実行、再配音、顔修復はREADMEでは確認できない。長動画人物替換の対応尺、必要VRAM、クラウド料金は不明。無料・非商用限定。 GitHub APIでライセンスを確認できていません。"
stars: 77
forks: 14
open_issues: 7
size_kb: 3161
language: "Python"
created: "2026-12-05"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 17
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/abcz88888/status/2135330107908935908"]
fetched_at: "2026-12-22T12:58:50.426224+00:00"
---

# H3-tela Studio

## 出来ること

- READMEによると、MiniMax-H3推論エンジンtelaを使い、多画像参照の動画生成、先頭・末尾フレーム指定、人物置換、画像生成を操作できる。素材管理、履歴、オンライン更新、MCP経由の操作にも対応すると説明されている。実用性・再現性は未確認。

## 目的・背景

- 動画生成や人物置換の設定を一つの画面にまとめ、素材と生成履歴を管理するローカル作業環境。MCPでは生成パラメータの変更、素材配置、生成の送信、履歴確認などを行えるとされる。

## 依存関係

- telaのWindows版、Qwen3VLテキストエンコーダー、MiniMax H3のVAEと用途別の剪定済み主モデルが必要。LoRA、ControlNet、超解像モデルなどは用途に応じて追加する。モデルは配布ZIPに含まれない。

## 実行条件

- Windows 10/11 64bit、NVIDIA GPU、ドライバー580以上。付属telaはCUDA 13.4版。無料で非商用利用に限定される。MCPで生成操作を行う際はアプリのウィンドウを開いておく。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesからfull ZIPを取得して展開し、exeを起動する。モデルをプログラム内のmodelsに配置するか、設定のモデルディレクトリに既存のComfyUI modelsフォルダーを指定する。MCPを使う場合は設定のAI控制（MCP）から設定をコピーし、対応クライアントのMCP設定に貼り付ける。ソース起動ではtela 0.5.20以上のWindows CUDA版をリポジトリ直下に展開し、python webui/server.pyを実行する。

## 変更履歴

- 2026-12-22: 初回登録
