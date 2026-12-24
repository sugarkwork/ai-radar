---
name: "pi-unhappy-index"
genre: "coding-agent"
url: "https://github.com/G36maid/pi-unhappy-index"
repo: "G36maid/pi-unhappy-index"
license: "unknown"
stars: 6
language: "TypeScript"
created: "2026-11-16"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 30
size_kb: 57
archived: false
flags: ["unverified"]
risk_notes: "README中の誤検知率などの数値と挙動説明は作者のセッションでの計測・説明であり、独立検証ではない。ライセンスは確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123310342616862854"]
fetched_at: "2026-12-24T22:27:34.877126+00:00"
---

# pi-unhappy-index

## 出来ること

- Piのtool_resultフックで、bashによるcatからのリダイレクト書き込みやPythonによるファイル編集を検知して注意を送り、成功したeditまたはwriteで未解決の注意カウントを減らす。別拡張のedit復旧ラダーは、edit失敗時にreadを促し、同じパスで連続失敗するとread後にwriteで上書きする手順へ案内する。

## 目的・背景

- シェルでファイルを変更する行為に絞って注意を出し、readや正当なPython実行などを一律に問題扱いしない設計。READMEによると、作者のセッション内計測ではplain catの検知のうち、旧ルールが誤って注意していた読み取りの多くがパイプでの絞り込みだったため、読み取りは対象から外した。

## 依存関係

- Piの拡張機構を利用する。READMEには、拡張ごとにtool_resultフックを登録し、pi.sendMessageで次のモデル要求前に別メッセージを送るとある。実行環境の詳細な依存関係はREADMEに記載されていない。

## 実行条件

- Piにパッケージとして追加するか、拡張ファイルを~/.pi/agent/extensions/へシンボリックリンクし、Piを再起動するか/reloadを実行する。状態はメモリ内にあり、session_start、/reload、プロセス再起動でリセットされる。READMEはLinuxで回避可能と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi pm add git:github.com/G36maid/pi-unhappy-index` を実行し、再起動または `/reload`。README記載のテストコマンドは `bun test test/hint.test.ts`。

## 変更履歴

- 2026-12-24: 初回登録
