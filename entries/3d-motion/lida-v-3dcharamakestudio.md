---
name: "Lida3DCharaMakeStudio v2"
genre: "3d-motion"
url: "https://github.com/Lida-V/3DCharaMakeStudio"
flags: ["unverified"]
risk_notes: "リポジトリ全体のライセンスは不明。READMEでは同梱参照モデル本体の再配布・改変販売を禁止している。外部生成サービスには別途接続設定と利用枠が必要で、具体的な料金は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "Lida-V/3DCharaMakeStudio"
stars: 74
forks: 12
open_issues: 0
size_kb: 182139
language: "Python"
created: "2026-12-05"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 55
commits_90d: 55
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tetumemo/status/2133904680304689366"]
fetched_at: "2026-12-23T11:04:11.846910+00:00"
---

# Lida3DCharaMakeStudio v2

## 出来ること

- READMEによると、デザインから3D化、リグ、表情、書き出しまでを10工程で管理するブラウザアプリ。GLB・VRMの表示、表情やモーションの確認、診断ボード、MCP経由のエージェント依頼に対応する。

## 目的・背景

- イラストやメモを起点に、制作計画と検品項目を整理し、工程ごとの依頼文をClaude CodeやCodexなどに渡すためのスタジオ。

## 依存関係

- 基本機能はWebブラウザ。ブリッジとMCPにはPython 3.9以降（標準ライブラリのみ）と対応エージェントが必要。画像・3D生成や編集にはBlender、選択した外部サービスの接続設定と利用枠を用いる。目の回転動画検査にはffprobeが必要。

## 実行条件

- HTML単体で計画・チェックリスト・依頼文作成が可能。3Dビューと統合検査にはWebGL 2およびWebAssembly対応ブラウザが必要。ブリッジ起動時は書き込み可能な展開先を使い、使用中はターミナルを開いておく。

対応言語: 画面は日本語・英語を切り替え可能。英語画面からの依頼では作者によるとエージェントが英語で応答する。（出典: https://github.com/Lida-V/3DCharaMakeStudio）
日本語対応: 日本語画面に対応。英語画面から依頼した場合も工程のルールは日本語で渡される。（出典: https://github.com/Lida-V/3DCharaMakeStudio）

## 最短手順

- 1. ZIPを展開し、3DCharaMakeStudio.htmlをブラウザで開く。
2. キャラ名、動きのレベル、品質を選び、Step 1〜10を進める。
3. 手動連携では依頼文をコピーしてエージェントへ貼り付ける。
4. 直接連携する場合はPython 3.9以降を用意し、Windowsではstart-bridge.cmd、macOSではstart-bridge.commandを起動する。
5. READMEのMCP設定例に従い3d-chara-make-studioを登録し、エージェントに「3Dキャラメイクスタジオを待ち受けて」と伝える。

## 変更履歴

- 2026-12-23: 初回登録
