---
name: "just"
genre: "other"
url: "https://github.com/casey/just"
repo: "casey/just"
license: "CC0-1.0"
stars: 37157
language: "Rust"
created: "2016-06-17"
updated: "2026-12-20"
forks: 975
open_issues: 168
commits_30d: 21
commit_cadence: "daily"
commits_90d: 55
size_kb: 18634
archived: false
flags: ["unverified"]
risk_notes: "READMEには、投稿にある複数エージェント間のパッチ比較・画面比較・レビュー手順や、justをそのワークフローに組み込む方法は記載されていない。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134789695469154686"]
fetched_at: "2026-12-21T03:20:03.607748+00:00"
---

# just

## 出来ること

- プロジェクト固有のコマンドをjustfile内のレシピとして保存し、`just RECIPE`で実行できる。READMEにはテスト用レシピの実行例がある。

## 目的・背景

- READMEはjustをコマンドランナーと説明し、ビルドシステムであるmakeの複雑さや特有の挙動を避ける用途を挙げている。

## 依存関係

- READMEによると、通常は`sh`が必要。WindowsではGit for Windows、GitHub Desktop、またはCygwinの`sh`をPATHから使えるようにするか、PowerShellなど別のシェルを設定できる。

## 実行条件

- READMEはLinux、macOS、Windows、その他のUnix系OSを挙げている。Windowsでは`sh`を利用するか、justfileの`shell`設定で別のシェルを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- justfileにレシピを記述し、`just RECIPE`で実行する。READMEの例では、`just test-all`を実行してテスト用コマンドを順に呼び出している。

## 変更履歴

- 2026-12-21: 初回登録
