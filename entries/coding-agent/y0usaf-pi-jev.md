---
name: "pi-jev"
genre: "coding-agent"
url: "https://github.com/y0usaf/pi-jev"
repo: "y0usaf/pi-jev"
license: "MIT"
stars: 170
language: "TypeScript"
created: "2026-09-16"
updated: "2026-10-31"
forks: 16
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 57
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122683876573102485"]
fetched_at: "2026-12-23T02:14:13.904098+00:00"
---

# pi-jev

## 出来ること

- Pi coding agent の拡張として、Jev による判断を追加する。ゲートは bash、write、edit の呼び出しを実行前に判定し、出力判定は既定で bash と codemode の結果を調べる。jev_ask ツールから、モデル自身が型付きの判断を依頼することもできる。READMEによると、既定のゲートはshadow modeで、判定に該当した呼び出しを通知する。enforce modeでは確認を求めるが、ヘッドレス実行では既定で警告にフォールバックする。APIエラー時はfail-openとなり、ツール呼び出しは続行される。

## 目的・背景

- ツールの実行意図をゲートで判断し、実行後に得られる出力も別途判定する構成。READMEは、実行前の意図判定だけではコマンド出力に現れた認証情報や失敗種別を判定できない点を、出力判定を設ける理由として説明している。これらはREADMEの機能説明であり、独立した実測結果ではない。

## 依存関係

- Pi coding agent と Jev API を利用する。拡張にはAPIキーが必要で、README記載の探索順は環境変数 TYPESAFE_API_KEY、設定ファイルの apiKey、apiKeyFile の順。キーがない場合は拡張が読み込まれた後に通知し、機能は動作しない。

## 実行条件

- READMEには Pi 0.99 の codemode 連携について記載がある。APIキーが必要。設定はユーザー領域の ~/.pi/agent/pi-jev.json またはプロジェクト領域の .pi/pi-jev.json に置け、プロジェクト設定が優先される。READMEはゲート要求に作業ディレクトリ、ツール名、直近のユーザーメッセージの先頭1200文字、ツール引数を送信すると説明しており、write/editでは引数にファイル内容が含まれる場合がある。出力判定も作業ディレクトリ、ツール名、引数、結果の設定文字数分を送る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例は `pi install npm:@y0usaf/pi-jev`。READMEによるとnpmでは0.2.0が配布され、後続版はタグ指定で `pi install git:github.com/y0usaf/pi-jev@v0.3.0` として導入する。設定を行う場合は `~/.pi/agent/pi-jev.json` または `.pi/pi-jev.json` にAPIキーとゲート・出力判定の設定を書く。READMEの設定例ではゲートと出力判定が有効、ゲートはshadow mode。導入・実機動作はこの確認では検証していない。

## 変更履歴

- 2026-12-23: 初回登録
