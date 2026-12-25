---
name: "Jev GUI Delegate"
genre: "agent-framework"
url: "https://github.com/YUTA-fywoo/jev-gui-delegate"
flags: ["unverified"]
risk_notes: "比較結果は作者による同一の合成4タスクの反復試験に限定される。Astraのtoken削減率にはキャッシュ入力を含み、Jevの追加使用量は別集計。総費用削減率や一般的な信頼性は不明。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "YUTA-fywoo/jev-gui-delegate"
stars: 164
forks: 0
open_issues: 1
size_kb: 1530
language: "Python"
created: "2026-09-25"
updated: "2026-09-27"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 22
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136092259921571958"]
fetched_at: "2026-12-25T01:00:36.739356+00:00"
---

# Jev GUI Delegate

## 出来ること

- Codex主モデルから目標と成功条件を受け取り、ローカルでGUI操作を実行する。決定的な照合はコードで処理し、意味判断が必要な場合にTypeSafe Jevを呼び出す。操作前の対象・範囲確認、操作後の値や画面状態の検証、進捗保存、停止・再開・ユーザーへの引き継ぎを備える。結果が不明な送信は自動再実行しない。

## 目的・背景

- GUI操作のたびに主モデルが画面を読み、控えを選択し、ツール結果を受け取る負担を減らす設計。作者は同じ4タスク・24アクションを2回比較し、キャッシュ入力を含むAstra tokenが89.6%と91.5%減少、タスク処理速度が3.05倍と3.53倍だったと報告している。Jevの使用量は別集計で、結果の一般化には限界がある。

## 依存関係

- Windows x64、Python 3.12、Node.js。READMEはMCP Python SDK、pywinauto、TypeSafeを上流として挙げる。Chrome経路にはCodexホストが提供する互換性のある公式ブラウザーセッションAPIが必要。Jev利用にはTypeSafe APIキーを使用する。

## 実行条件

- ネイティブGUIには対話可能なWindowsデスクトップが必要。Chromeはホストの公式セッションを再利用し、個人プロファイルの複製やCookieの抽出は行わない。DOM・アクセシビリティ情報の取得が前提で、Canvas、画像理解、安全なデスクトップ、一部のフレーム内操作には制約がある。設定は歴史的な試験版jev-1.13.0に固定され、サーバー版変更時には再検証が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows完全インストールパッケージを継続利用するフォルダーに展開し、install-skill.cmdを実行する。set-key.cmdで自分のTypeSafeキーを設定し、Codexで公式Chromeプラグインを接続する。インストーラーはユーザー単位のMCP・skill・ルーティング設定を変更し、バックアップと競合確認を行う。health.cmdは準備状態を確認し、verify.cmd等のライブ検証はJevサービスを呼び出す。ソース導入ではPython 3.12のvenvを作成し、requirements.lockをハッシュ必須でインストール後、scripts/setup-runtime.pyとgui_delegate/testsのunittestを実行する。

## 変更履歴

- 2026-12-25: 初回登録
