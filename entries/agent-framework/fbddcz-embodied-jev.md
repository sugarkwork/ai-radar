---
name: "EmbodiedJev（行知）"
genre: "agent-framework"
url: "https://github.com/FBddcz/embodied-jev"
flags: ["unverified"]
risk_notes: "README記載の実験結果はリポジトリ作者による報告で、独立検証は未確認。Windowsの起動方法は記載されているが、READMEで確認済みとされる環境はmacOSとLinux CI。"
repo: "FBddcz/embodied-jev"
stars: 345
forks: 14
open_issues: 2
size_kb: 99876
language: "Python"
created: "2026-09-20"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136454592762163377"]
fetched_at: "2026-12-25T18:02:47.176040+00:00"
---

# EmbodiedJev（行知）

## 出来ること

- MuJoCoとFranka Pandaを使う3つのシミュレーション課題で、規則ベースラインや接続したモデルによる判断を試せる。モデル接続、実験の実行・一時停止・単ステップ操作、軌跡再生、JSON出力、複数モデル比較に対応するとREADMEに記載されている。

## 目的・背景

- READMEでは、ロボット実機や事前学習を用意せずに、観察から判断、実行、フィードバックまでの具身AI実験をブラウザーで試すワークベンチとして説明されている。モデルの判断と、制御プログラムによる動作変換・安全確認・物理状態の評価を分けている。

## 依存関係

- README記載の基本環境はPython 3.11以上、Node.js 22.12以上、Git。MuJoCoを使い、PythonパッケージとNode依存関係をインストールして起動する。MiniCPM5-2Bを使う場合は追加依存関係とモデル重みが必要。

## 実行条件

- macOS/Linuxでは仮想環境を作成し、`python -m pip install -e .`、`npm ci`、`npm run build`を実行してから`embodied-jev serve --port 8090`で起動する。Windows向けPowerShell手順もREADMEにある。規則ベースラインはAPIキー・GPU・モデル重みなしで実行できるが、初回の依存関係インストールにはネットワーク接続が必要。クラウドモデル利用時は各サービスの接続情報が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリをcloneしてPython仮想環境を作成し、Python依存関係とNode依存関係をインストールしてビルドする。サーバー起動後にブラウザーで開き、課題を選択して規則ベースラインの「実験を実行」を押す。READMEでは既定のデモはモデル呼び出し0回と説明されている。

## 変更履歴

- 2026-12-25: 初回登録
