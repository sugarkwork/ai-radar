---
name: "Super FURU AI 4-koma System for Muse v0.0.9"
genre: "agent-framework"
url: "https://github.com/FURUYAN1234/super-furu-4koma-muse"
repo: "FURUYAN1234/super-furu-4koma-muse"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-31"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 2542
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/FURUYAN123456/status/2138820380794237387"]
fetched_at: "2027-01-01T09:15:14.623186+00:00"
---

# Super FURU AI 4-koma System for Muse v0.0.9

## 出来ること

- Muse内のAnimaを使い、チャットで台本から作画・組版・検査まで進めて漫画ページを作成する。任意で自分のPC上のComfyUIにも接続でき、利用可能なモデルや部品に応じて作画する。絵を描き直さずにコマ割りや会話の配置を調整する手順も説明されている。

## 目的・背景

- MuseのAIエージェントに依頼して漫画を作るためのシステム。Muse内だけで使う方法と、ローカルPCのComfyUIを使う方法を案内する。

## 依存関係

- Muse内で使う場合はMuseのLinux仮想環境とAnimaを利用する。初回はモデルや依存ソフトの取得に通信が必要で、フォントとモデルは別途用意する。PC接続モードでは、Tailscale接続、ComfyUI、および選んだモデルに必要な部品を用意する。

## 実行条件

- Museの利用条件と仮想環境の制限が適用される。PC接続の新規入門セットはWindows x64とNVIDIA向けで、事前検査の目安は搭載メモリ8 GB、NVIDIA専用メモリ4 GiB、空き容量16 GiB。既存ComfyUI環境ではこの基準で止めない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Museだけで使う場合は、GitHubのCodeからZIPを取得し、自分のMuseチャットに添付して「設定して」と依頼する。PCで描く場合はREADMEのPC-Start.cmd手順で既存ComfyUIを選ぶか入門セットを準備し、ComfyUIを起動してからTailscaleでMuseと接続する。接続ファイルを自分のMuseに添付し、使用モデルを指定して作画を依頼する。

## 変更履歴

- 2027-01-01: 初回登録
