---
name: "hushface"
genre: "coding-agent"
url: "https://github.com/timqian/hushface"
repo: "timqian/hushface"
license: "MIT"
stars: 6
language: "Shell"
created: "2026-11-18"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 76
archived: false
flags: ["unverified"]
risk_notes: "READMEではモデルとLoRAの利用条件・ライセンスは確認できない。モデルの初回取得には約22 GBのダウンロードが必要で、記載の対応条件はApple Silicon搭載Mac、macOS 13以上、空きメモリ22 GB以上、モデル用ディスク容量と追加10 GB。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123672739886100489"]
fetched_at: "2026-12-25T16:35:08.372306+00:00"
---

# hushface

## 出来ること

- READMEによると、PiとQwen3.8-27BのPi向けLoRAをllama.cppでローカル実行するコーディングエージェント環境を用意する。`hushface`で起動し、Piの引数も渡せる。サーバーの起動・停止・状態確認、ログ表示、診断、モデル取得元の選択などのコマンドがある。

## 目的・背景

- READMEでは、配布物にNode、Pi、llama.cppを同梱してインストール時の前提ソフトを減らし、モデル重みは初回起動時に別途取得する構成としている。モデル取得後の処理はローカル・オフラインで動くと説明されている。

## 依存関係

- バンドル版はNode、Pi、llama.cppを含む73 MBのファイルを使用し、モデル重みとLoRAは初回起動時に取得する。README記載ではHugging FaceとModelScopeを取得元として選択またはフォールバックできる。ソース版は利用者側のNode、Pi、llama.cppを使う。

## 実行条件

- README記載の対応条件はApple Silicon（arm64）搭載Mac、macOS 13以上、空きメモリ22 GB以上（32 GB以上を推奨）、モデル重み用のディスク容量に加えて10 GB。初回に約22 GBをダウンロードする。必要メモリに応じて量子化設定を選び、`--quant`で上書きできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のバンドル版手順は `curl -LsSf https://hushface.com/install.sh | sh` の後に `hushface` を実行する。初回起動時にマシン条件を確認し、モデル取得元と約22 GBのダウンロードを選択・確認する。起動後は `hushface -p "fix the failing test"` のようにプロンプトを渡せる。

## 変更履歴

- 2026-12-25: 初回登録
