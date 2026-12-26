---
name: "OmniTools"
genre: "other"
url: "https://github.com/iib0011/omni-tools"
repo: "iib0011/omni-tools"
license: "MIT"
stars: 10997
language: "TypeScript"
created: "2024-06-13"
updated: "2026-12-07"
forks: 812
open_issues: 127
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 85
size_kb: 5788
archived: false
flags: ["unverified"]
risk_notes: "READMEは全ファイルがクライアント側で処理され、端末外へ出ないと説明しているが、この精査では実装や通信を独立確認していない。日本語UIはREADME記載の翻訳状況で66%（欠落キー603）。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2124211269808910485"]
fetched_at: "2026-12-26T15:22:44.890599+00:00"
---

# OmniTools

## 出来ること

- 画像のリサイズ・変換・編集、動画のトリミング・逆再生、PDFの分割・結合・編集のほか、テキスト整形、日付・時刻変換、数学計算、JSON・CSV・XMLツールなどを提供するとREADMEに記載されています。

## 目的・背景

- 日常的な画像・動画・PDF操作やデータ処理向けのツールを、セルフホストできるWebアプリにまとめるプロジェクトです。READMEはファイルがクライアント側で処理され、端末外へ送信されないと説明していますが、通信挙動は独立確認していません。

## 依存関係

- READMEではReact、TypeScript、Material UIを使ったプロジェクトと説明されています。利用者向けのDocker起動手順ではDockerが必要です。

## 実行条件

- Dockerを使う場合は、README記載のコマンドで`iib0011/omni-tools:latest`を起動し、ホストの8080番ポートをコンテナの80番へ割り当てます。Docker Composeの例も掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerが利用できる環境で、README記載のコマンドを実行します。

```bash
docker run -d --name omni-tools --restart unless-stopped -p 8080:80 iib0011/omni-tools:latest
```

その後、同じマシンのポート8080からアプリへアクセスします。

## 変更履歴

- 2026-12-26: 初回登録
