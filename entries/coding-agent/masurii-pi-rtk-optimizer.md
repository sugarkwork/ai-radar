---
name: "pi-rtk-optimizer"
genre: "coding-agent"
url: "https://github.com/MasuRii/pi-rtk-optimizer"
repo: "MasuRii/pi-rtk-optimizer"
license: "MIT"
stars: 301
language: "TypeScript"
created: "2026-03-01"
updated: "2026-07-03"
forks: 38
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1575
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能と設定を説明するが、効果の独立測定は示していない。read出力の圧縮・ソースフィルタリングは情報を失う場合があり、既定では無効。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2125122377369432463"]
fetched_at: "2026-12-28T00:17:09.639998+00:00"
---

# pi-rtk-optimizer

## 出来ること

- Pi coding agent向けの拡張。bashコマンドをインストール済みの`rtk rewrite`に委譲して書き換えるほか、bash/read/grep等のツール出力を段階的に圧縮するとREADMEに記載。ANSI除去、テスト結果の集約、ビルド出力のエラー・警告抽出、git出力の簡略化、検索結果のファイル別整理などに対応。自動書き換えと提案のみのモード、設定用TUI、セッション内の圧縮統計も記載されている。

## 目的・背景

- ツール出力のノイズを減らし、AIエージェントに渡すコンテキスト量を抑えることを目的としている。削減効果の独立測定値はREADMEに示されていない。

## 依存関係

- コマンド書き換えにはホスト環境で利用可能な`rtk`バイナリが必要。READMEによると、未導入時は元のコマンドを変更せず実行するガードがある。

## 実行条件

- README記載の対応プラットフォームはmacOS、Linux、Windows。Piの拡張として指定のグローバルまたはプロジェクト拡張フォルダに配置するか、`pi install npm:pi-rtk-optimizer`または`pi install git:github.com/MasuRii/pi-rtk-optimizer`で導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで`pi install npm:pi-rtk-optimizer`を実行して導入し、`rtk`バイナリを利用可能にする。Pi上で`/rtk`を実行すると設定モーダルを開ける。`/rtk verify`でバイナリの利用可否、`/rtk stats`で現在のセッションの圧縮統計を確認できる。

## 変更履歴

- 2026-12-28: 初回登録
