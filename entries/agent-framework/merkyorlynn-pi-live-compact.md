---
name: "Pi Live Compact"
genre: "agent-framework"
url: "https://github.com/MerkyorLynn/pi-live-compact"
flags: ["unverified"]
risk_notes: "README記載のベンチマークは作者による報告で、独立した実測としては確認していません。各環境での効果や再現性も未確認です。"
repo: "MerkyorLynn/pi-live-compact"
stars: 34
forks: 1
open_issues: 1
size_kb: 12485
language: "JavaScript"
created: "2026-11-12"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 34
commits_90d: 62
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124035114074046702"]
fetched_at: "2026-12-26T10:15:58.739258+00:00"
---

# Pi Live Compact

## 出来ること

- Piの履歴投影とusageコールバックを使い、長いツール結果の入口アーカイブ（L1）、完了タスクの剪裁（L2）、モデルへの段階折り畳み依頼（L3）を行う拡張です。READMEによると拡張自身はモデルを呼び出しません。アーカイブや折り畳みの原文は、`live_compact_context`などで検索・読み戻せます。Pi TUIとPi Webでは状態表示やセッション単位の制御コマンドも利用できます。

## 目的・背景

- READMEでは、Piのネイティブな履歴編集・usage情報を利用して、コンテキストを段階的に管理する設計と説明されています。Pi標準のウィンドウ圧縮はフォールバックとして残ります。作者は複数のベンチマーク結果も掲載していますが、これらはREADME上の作者報告であり、独立検証済みの結果ではありません。

## 依存関係

- READMEの説明では、Piホストのネイティブ`context_edit`履歴投影、`usage`コールバック、`tool_result`および`turn_end`イベントを利用します。別途必要なパッケージや導入コマンドは、提供されたREADME本文では確認できません。

## 実行条件

- Pi上で動作する拡張です。永続化セッションでは設定をShadowディレクトリ内の`.settings`に保存し、メモリセッションでは現在の実行中のみ有効とREADMEにあります。Billion Contextが制御中、または独立したPenro Loopを検出した場合は、新規アーカイブと履歴改変を停止すると説明されています。必要なPiの最小バージョンや対応OSは、提供されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された利用方法：1. 三層融合モードは環境変数なしで利用します。2. Pi内で`/live-compact status`または`/live-compact help`を実行して状態や用法を確認します。3. 必要に応じて`/live-compact preset latest`でプリセットを切り替え、`/live-compact freeze`、`/live-compact disable`で現在のセッションの処理を止めます。4. L1またはL3が有効な場合、`live_compact_context`の`read`や`find`操作で保存された履歴を確認します。導入手順そのものは提供されたREADME本文に見当たりません。

## 変更履歴

- 2026-12-26: 初回登録
