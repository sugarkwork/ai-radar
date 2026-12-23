---
name: "iOSアプリにMCPサーバーを組み込み、AIエージェントからデバッグ機能を操作する"
genre: "mcp-server"
url: "https://techblog.goinc.jp/entry/2026/12/20/090000"
published: "2026-12-20"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/yasushia/status/2133887364472938603"]
fetched_at: "2026-12-23T11:50:40.677422+00:00"
---

# iOSアプリにMCPサーバーを組み込み、AIエージェントからデバッグ機能を操作する

## テーマ

- iOSアプリ内にMCPサーバーを組み込み、AIエージェントから位置情報やAPIモックのデバッグ設定を操作する実装。作者の環境ではXcodeとSimulatorをホストMac、エージェントをDocker Sandboxesで動かす。

## 著者の主張

- 作者はNetworkのNWListenerでTCP接続を受け、HTTPのPOST /mcpを解析してinitialize、tools/list、tools/callに振り分けたと説明する。ツールに入力スキーマを定義し、実行時にも引数を検証する。位置情報設定ではUIとMCPから共通の保存・適用処理を呼ぶ。DebugかつSimulator限定で起動し、前面状態、編集中の画面、独自のinstance_idを確認して変更を制御する。get_debug_stateで対象を確認し、変更時にinstance_idを渡す構成を紹介している。

## 裏取り・注意点

- 記事にはNWListenerの待受設定、初期化応答、set_debug_locationのスキーマ、座標適用処理、Swiftのビルド条件の例がある。著者による実装報告であり、実用性・再現性は独立に未確認（unverified）。HTTP解析やサーバー全体の実装は掲載例だけでは完結しない。instance_idは独自の対象識別子で認証情報ではない。作者の構成はループバック待受とOrigin付き要求の拒否を採用し、認証追加も推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GO Tech Blog、和尚、2026-12-20公開。https://techblog.goinc.jp/entry/2026/12/20/090000

## 変更履歴

- 2026-12-23: 初回登録
